# 実装指示書 — GitHub Markdown RAG MCP サーバー

> このドキュメントは Claude Code に実装させるためのハンドオフ仕様書です。
> 構成・契約・落とし穴をまとめてあります。着手前に「重要な注意」を必ず読んでください。

---

## 0. このプロジェクトは何か

GitHub 上の複数リポジトリの **Markdown ドキュメントを横断セマンティック検索できる MCP サーバー**を AWS マネージドサービスで構築する。Claude Code / Codex から MCP 経由で `search_docs` / `list_repos` を呼べる状態がゴール。

**学習用途**。最優先は「最小コスト・シンプル・後から私有 Repo に拡張可能」。可用性 SLA や本番運用は対象外。

### スコープ
- ✅ Public GitHub Repo の `.md` / `.mdx` を取り込み、横断/Repo 絞り込み検索
- ✅ 全リソースを **ap-northeast-1（東京）に集約**
- ✅ Terraform 一発デプロイ（手動は Bedrock モデルアクセス有効化と Cognito Secret 取り回しのみ）
- ❌ コード本体（`.go`/`.ts` 等）の RAG 化 → **非対象**（LSP + Claude Code 標準機能で足りるため）
- ❌ ハイブリッド検索 / OpenSearch → 非対象（S3 Vectors でセマンティックのみ）
- ❌ リアルタイム同期（Webhook）→ 非対象（cron 日次で十分）

---

## 1. 技術スタック（バージョン固定）

| 要素 | 採用 |
| --- | --- |
| リージョン | `ap-northeast-1` 単一 |
| IaC | Terraform `>= 1.10` / `hashicorp/aws ~> 6.49` / `hashicorp/awscc ~> 1.87`（2026-06 時点の最新。`terraform init -upgrade` 後に `.terraform.lock.hcl` を commit すること） |
| Lambda ランタイム | **Go 1.26.x**（2026-06 時点の最新安定版）→ `provided.al2023` / `arm64` / handler `bootstrap`。`go.mod` の `go` ディレクティブも `1.26` に。SDK 類（`aws-sdk-go-v2/*`, `aws-lambda-go`）は `go get -u ./...` で最新へ |
| ベクトルストア | **Amazon S3 Vectors**（`S3_VECTORS`、1024次元、cosine） |
| Knowledge Base データソース | **CUSTOM**（GitHub ネイティブコネクタは存在しない） |
| 埋め込みモデル | Titan Text Embeddings V2 `amazon.titan-embed-text-v2:0`（1024次元） |
| Inbound 認証 | **CUSTOM_JWT**（Cognito User Pool + M2M Client Credentials Flow） |
| 同期トリガ | EventBridge Scheduler（日次 cron） |

---

## 2. アーキテクチャ

```
[Claude Code / Codex]
   │  Authorization: Bearer <JWT (Cognito M2M)>
   ▼
AgentCore Gateway (MCP, Streamable HTTP, JSON-RPC 2.0)
   │  Inbound: CUSTOM_JWT (Cognito)   Outbound: Gateway IAM Role
   ▼
Lambda: mcp-rag-server (Go arm64)
   │  bedrock-agent-runtime:Retrieve  (filter: repo == <owner/name>)
   ▼
Bedrock Knowledge Base (S3 Vectors index, CUSTOM data source)
   ▲
   │  IngestKnowledgeBaseDocuments (sourceType=IN_LINE, inlineAttributes)
Lambda: github-sync (Go arm64)  ◀── EventBridge Scheduler (daily)
   │  GitHub REST (public=anonymous / private=PAT via Secrets Manager)
   ▼
github.com
```

---

## 3. MCP ツール仕様

```jsonc
// search_docs: 登録 Repo を横断セマンティック検索。repo 指定で1リポジトリに絞る
{
  "name": "search_docs",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": { "type": "string", "description": "自然言語クエリ（必須）" },
      "repo":  { "type": "string", "description": "owner/name。省略時は全 Repo 横断" },
      "top_k": { "type": "number", "description": "返すチャンク数。既定 5" }
    },
    "required": ["query"]
  }
}

// list_repos: インデックス済みリポジトリ一覧
{
  "name": "list_repos",
  "inputSchema": { "type": "object", "properties": {} }
}
```

`search_docs` の戻り値（任意 JSON で可。下記形式を採用）:
```json
{ "results": [{ "repo": "...", "path": "...", "url": "...", "score": 0.83, "text": "..." }],
  "count": 3, "filter": "owner/name" }
```

---

## 4. 実装上の「契約」— ここを外すと動かない

### 4.1 AgentCore Gateway → Lambda 呼び出し契約
- `event` には **inputSchema の properties が平坦に展開された JSON** が入る（`{"query": "...", "repo": "...", "top_k": 5}`）。
- 呼ばれたツール名は **`context.ClientContext.Custom["bedrockAgentCoreToolName"]`** に入る。形式は **`<target_name>___<tool_name>`**（アンダースコア **3つ** 区切り）。
  ```go
  parts := strings.SplitN(custom["bedrockAgentCoreToolName"], "___", 2)
  tool := parts[1] // "search_docs" など
  ```
- 戻り値は **valid JSON を返せば Gateway が MCP レスポンスに自動ラップする**。`content` ブロック整形は不要。
  - フォールバック: もし Claude Code 側で表示が崩れたら `{"content":[{"type":"text","text":"<json文字列>"}]}` 形式に変える。

### 4.2 Retrieve API + メタデータフィルタ
- SDK: `github.com/aws/aws-sdk-go-v2/service/bedrockagentruntime` の `Retrieve`。
- `repo` 絞り込みは `retrievalConfiguration.vectorSearchConfiguration.filter` に `equals`:
  ```go
  vsCfg.Filter = &bart.RetrievalFilterMemberEquals{
    Value: bart.FilterAttribute{ Key: aws.String("repo"),
      Value: smithydoc.NewLazyDocument(repo) },
  }
  ```
- **`RetrieveAndGenerate` は使わない**（クライアント側 LLM と二重生成になる）。`Retrieve` のみ。

### 4.3 KB への投入（github-sync 側）
- CUSTOM データソースに `IngestKnowledgeBaseDocuments` で **`sourceType=IN_LINE`** として Markdown 本文を直接投入（S3 経由しない）。
- 各ドキュメントに付与する `metadata.inlineAttributes`: **`repo` / `path` / `branch` / `sha` / `url`**（すべて STRING）。
- `customDocumentIdentifier.id = "<repo>#<path>"` で冪等に。ツリーから消えたファイルは `DeleteKnowledgeBaseDocuments` で同 id 指定削除。
- **同時実行上限**: `IngestKnowledgeBaseDocuments` + `DeleteKnowledgeBaseDocuments` 合計でアカウント10。バッチ25件/call・並行度に注意。

---

## 5. リポジトリ構成

```
.
├── go/
│   ├── cmd/
│   │   ├── mcp-rag-server/main.go   # Gateway target: search_docs / list_repos ディスパッチ
│   │   └── github-sync/main.go      # Scheduler起動: GitHub→KB ingest
│   ├── internal/
│   │   ├── bedrockkb/retrieve.go    # Retrieve ラッパ + filter builder
│   │   ├── bedrockkb/ingest.go      # Ingest/Delete ラッパ
│   │   ├── github/client.go         # GitHub REST (anonymous / PAT 切替)
│   │   └── tools/dispatch.go        # tool 名分割 + ハンドラ
│   ├── go.mod
│   └── Makefile                     # build → bootstrap (GOOS=linux GOARCH=arm64)
└── terraform/
    ├── main.tf  variables.tf  outputs.tf
    └── terraform.tfvars             # repos / github_auth_mode を編集
```

`terraform.tfvars` 例:
```hcl
project          = "mcp-rag"
region           = "ap-northeast-1"
github_auth_mode = "public"   # 後で "pat"
repos = [
  { owner = "aws",       name = "aws-sdk-go-v2",           branch = "main" },
  { owner = "hashicorp", name = "terraform-provider-aws",  branch = "main" },
]
```

---

## 6. Terraform で作るリソース

- Cognito: User Pool / Domain / Resource Server(scope `invoke`) / M2M App Client(`client_credentials`)
- S3 Vectors（**awscc プロバイダ**）: `awscc_s3vectors_vector_bucket` / `awscc_s3vectors_index`
  - 1024次元 / float32 / cosine、`non_filterable_metadata_keys = ["AMAZON_BEDROCK_TEXT","AMAZON_BEDROCK_METADATA"]`
- Bedrock KB: `aws_bedrockagent_knowledge_base`（`storage_configuration.type="S3_VECTORS"`）
- データソース: `aws_bedrockagent_data_source`（`data_source_configuration.type="CUSTOM"`）
- Lambda × 2: `mcp-rag-server` / `github-sync`
- AgentCore: `aws_bedrockagentcore_gateway`（`authorizer_type="CUSTOM_JWT"`, `protocol_type="MCP"`）+ `aws_bedrockagentcore_gateway_target`（Lambda、ツールスキーマ）
- `aws_lambda_permission`（principal `bedrock-agentcore.amazonaws.com`）
- EventBridge: `aws_scheduler_schedule`（`cron(0 18 * * ? *)` = 03:00 JST）。変数 `enable_schedule`（既定 `true`）で `state` を `ENABLED`/`DISABLED` 切替。完全手動運用も可
- IAM ロール: KB / Lambda×2 / Gateway / Scheduler（最小権限）

主要 IAM:
- KB ロール: `bedrock:InvokeModel`(titan-embed) + `s3vectors:*`(対象 bucket/index)
- server Lambda: `bedrock:Retrieve`(KB ARN)
- sync Lambda: `bedrock:IngestKnowledgeBaseDocuments` / `DeleteKnowledgeBaseDocuments`(+ private 時 `secretsmanager:GetSecretValue`)
- Gateway ロール: `lambda:InvokeFunction`(server Lambda)

outputs: `gateway_url` / `cognito_token_endpoint` / `cognito_m2m_client_id` / `cognito_m2m_client_secret`(sensitive)

---

## 7. ⚠️ 重要な注意（実装前に必読）

1. **このサービスは新しく、Terraform リソースの引数名が API と食い違う/変わる可能性がある。**
   - 例: API は `inlinePayload`（単数）だが Terraform は `inline_payloads`（複数・繰り返しブロック）。
   - **必ず `terraform plan` で最新スキーマと突き合わせてから apply すること。** 本書の HCL ブロック名（`target_configuration.mcp.lambda.tool_schema.inline_payloads`、`credential_provider_configuration.gateway_iam_role`、`authorizer_configuration.custom_jwt_authorizer` 等）は aws v6.49 時点の想定。差異があればプロバイダのドキュメントを正とする。
2. **Bedrock の Model access 有効化は手動。** コンソールで `amazon.titan-embed-text-v2:0` を有効化（Terraform 不可、アカウント単位）。
3. **GitHub REST の anonymous rate limit は 60 req/hour（IP単位）。** Repo数×ファイル数が超えるなら public でも PAT 推奨。
4. **Cognito M2M トークンは既定60分で失効。** `claude mcp add` のヘッダ固定だと401になる。検証は都度トークン再取得 or `mcp-remote` ブリッジ。
5. **S3 Vectors はハイブリッド検索（BM25）非対応。** セマンティックのみ。識別子完全一致が要るならスコープ外（OpenSearch が必要になりコスト復活）。
6. **Secret を Terraform state に平文で残さない配慮。** 学習用は許容だが、本番化時は SSM/Secrets へ手動マイグレート。

---

## 8. ビルド & デプロイ手順

```bash
# 1. Go ビルド（arm64 / bootstrap）
cd go && make build            # dist/{mcp-rag-server,github-sync}/bootstrap を生成

# 2. インフラ
cd ../terraform
terraform init
terraform plan                 # ← 7-1 のスキーマ確認を必ず実施
terraform apply

# 3. 初回フル同期
aws lambda invoke --function-name mcp-rag-sync \
  --payload '{"full":true}' /tmp/out.json --region ap-northeast-1
# CloudWatch Logs /aws/lambda/mcp-rag-sync で投入件数を確認

# 4. 疎通（Bearer取得 → tools/list）
TOKEN=$(curl -s -X POST "$(terraform output -raw cognito_token_endpoint)" \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u "$(terraform output -raw cognito_m2m_client_id):$(terraform output -raw cognito_m2m_client_secret)" \
  -d 'grant_type=client_credentials&scope=mcp-rag/invoke' | jq -r .access_token)

curl -s "$(terraform output -raw gateway_url)" \
  -H "Authorization: Bearer ${TOKEN}" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# 5. Claude Code 登録
claude mcp add --transport http mcp-rag \
  "$(terraform output -raw gateway_url)" \
  --header "Authorization: Bearer ${TOKEN}"
```

検証: Claude Code で `/mcp` → `rag___search_docs` / `rag___list_repos` が見えること。`search_docs` を `repo` 有り/無しで叩いて結果差分を確認。

### 8.1 同期の運用（手動 / 定期）

`github-sync` Lambda は **EventBridge Scheduler（定期）と手動の両方**から起動できる。同じ Lambda が両方の入口。

**手動同期（いつでも実行可）**
```bash
# フル同期（全 Markdown を再走査して投入。初回 & 構成変更時）
aws lambda invoke --function-name mcp-rag-sync \
  --payload '{"full":true}'  --cli-binary-format raw-in-base64-out \
  /tmp/out.json --region ap-northeast-1

# 増分同期（前回から sha が変わったファイルだけ。日次相当を手で打つ場合）
aws lambda invoke --function-name mcp-rag-sync \
  --payload '{"full":false}' --cli-binary-format raw-in-base64-out \
  /tmp/out.json --region ap-northeast-1

cat /tmp/out.json   # {"ingested":N,"deleted":M,"skipped":K} を返す想定
```
- マネジメントコンソールからでも Lambda の **Test** ボタンに `{"full":true}` を入れれば同じ。
- `payload` の `full` フラグの解釈は `github-sync/main.go` 側で実装する（`true`=全件 Ingest、`false`=sha 差分のみ）。
- **定期同期だけで十分なら手動は不要**。逆に **完全に手動運用したいなら** `aws_scheduler_schedule` の `state = "DISABLED"` にする（または該当リソースを作らない）変数 `enable_schedule` を用意しておくと切り替えやすい。
- Repo を `terraform.tfvars` に追加した直後は、`terraform apply` 後に **フル同期を1回手動で**叩くと即反映できる（次回 cron を待たなくてよい）。


---

## 9. 私有 Repo への拡張（後日・差分のみ）

1. GitHub で fine-grained PAT（`Contents: Read`）発行
2. Secrets Manager に `mcp-rag/github-pat`（キー `pat`）作成
3. `terraform.tfvars` を `github_auth_mode = "pat"` に変更 → `terraform apply`
   （sync Lambda の env `GITHUB_AUTH_MODE`/`GITHUB_PAT_SECRET_ARN` と IAM が自動更新）
4. 再同期 `aws lambda invoke ... mcp-rag-sync`

**KB / Gateway / 検索ロジックは一切変更不要。** 変わるのは GitHub クライアントの認証ヘッダだけ。

---

## 10. やらないこと（Anti-goals）

- AgentCore を us-east-1、KB を東京に分割 → 東京GA済みなので無意味（クロスリージョン課金/遅延だけ増える）
- Web Crawler コネクタで github.com を直接クロール → rate limit / 規約 / メタデータ貧弱
- `RetrieveAndGenerate` を Lambda から呼ぶ → クライアント LLM と二重生成
- 初期から Webhook 連携 → 学習用途には過剰、cron で十分
- コード本体の RAG 化 → LSP + Claude Code 標準機能を使う

---

## 11. コスト感（参考）

学習用途（月数十クエリ・500ファイル想定）で **概ね $0.2〜1.0/月**。支配項は Titan 埋め込み（入力トークン量）と Lambda 実行時間。S3 Vectors のアイドル固定費はほぼゼロ。**OpenSearch Serverless を選ぶと最低 ~$350/月の固定費**が乗るので学習用途では選ばない。不要時は `terraform destroy` で一掃可能。
