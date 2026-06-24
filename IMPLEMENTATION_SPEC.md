# 実装指示書 — GitHub Markdown RAG MCP サーバー

> このドキュメントは Claude Code に実装させるためのハンドオフ仕様書です。
> 構成・契約・落とし穴をまとめてあります。着手前に「重要な注意」を必ず読んでください。

---

## 0. このプロジェクトは何か

GitHub 上の複数リポジトリの **Markdown ドキュメントを横断セマンティック検索できる MCP サーバー**を AWS マネージドサービスで構築する。Claude Code / Codex から MCP 経由で `search_docs` / `list_repos` を呼べる状態がゴール。

**学習用途**。最優先は「最小コスト・シンプル・後から私有 Repo に拡張可能」。加えて **AWS CDK v2 / TypeScript を実践で学ぶこと**も目的に含める。可用性 SLA や本番運用は対象外。

### スコープ
- ✅ Public GitHub Repo の `.md` / `.mdx` を取り込み、横断/Repo 絞り込み検索
- ✅ 全リソースを **ap-northeast-1（東京）に集約**
- ✅ CDK 一発デプロイ（手動は Bedrock モデルアクセス有効化と Cognito Secret 取り回しのみ）
- ❌ コード本体（`.go`/`.ts` 等）の RAG 化 → **非対象**（LSP + Claude Code 標準機能で足りるため）
- ❌ ハイブリッド検索 / OpenSearch → 非対象（S3 Vectors でセマンティックのみ）
- ❌ リアルタイム同期（Webhook）→ 非対象（cron 日次で十分）

---

## 1. 技術スタック（バージョン固定）

| 要素 | 採用 |
| --- | --- |
| リージョン | `ap-northeast-1` 単一 |
| IaC | **AWS CDK v2 (TypeScript)** `aws-cdk-lib ~> 2.x`（2026-06 時点の最新）/ Node.js 22 LTS / TypeScript 5.x。**CDK L2 があるものは L2 を優先**し、AgentCore Gateway は `aws-cdk-lib/aws-bedrockagentcore` の `Gateway` / `GatewayTarget` / `LambdaTargetConfiguration` を使う。S3 Vectors など L2 が無い・追従待ちのものだけ CloudFormation L1 `CfnResource`（または最終手段として `AwsCustomResource`）で書く。`package-lock.json` を commit すること |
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
AgentCore Gateway (MCP Streamable HTTP, JSON-RPC 2.0)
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
- Claude Code / Codex → AgentCore Gateway は **MCP Streamable HTTP**。レスポンス content-type として `text/event-stream` はあり得るが、旧 SSE transport 前提では設計しない。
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
│   ├── events/                      # local invoke 用 JSON（search_docs / full sync）
│   ├── go.mod
│   └── Makefile                     # test / build / package / local-invoke
├── cdk/
    ├── bin/app.ts                  # CDK App エントリ
    ├── lib/mcp-rag-stack.ts        # スタック定義（S3 Vectors / KB / Cognito / Lambda / Gateway）
    ├── config.ts                   # repos / githubAuthMode を編集
    ├── cdk.json
    └── package.json  tsconfig.json
└── .github/workflows/
    ├── ci.yml                      # go test + npm build + cdk synth
    └── deploy.yml                  # main/manual で cdk deploy
```

`cdk/config.ts` 例:
```ts
export const config = {
  project: "mcp-rag",
  region: "ap-northeast-1",
  githubAuthMode: "public",   // 後で "pat"
  repos: [
    { owner: "aws",       name: "aws-sdk-go-v2",          branch: "main" },
    { owner: "hashicorp", name: "terraform-provider-aws", branch: "main" },
  ],
} as const;
```

---

## 6. CDK で作るリソース

- Cognito: `UserPool` / `UserPoolDomain` / `UserPoolResourceServer`(scope `invoke`) / `UserPoolClient`(M2M `client_credentials`)
- S3 Vectors（**CloudFormation L1 `CfnResource`**）: `AWS::S3Vectors::VectorBucket` / `AWS::S3Vectors::Index`
  - 1024次元 / float32 / cosine、`NonFilterableMetadataKeys = ["AMAZON_BEDROCK_TEXT","AMAZON_BEDROCK_METADATA"]`
- Bedrock KB: `CfnKnowledgeBase`（`storageConfiguration.type="S3_VECTORS"`）
- データソース: `CfnDataSource`（`dataSourceConfiguration.type="CUSTOM"`）
- Lambda × 2: `lambda.Function`（`runtime=PROVIDED_AL2023` / `architecture=ARM_64` / `handler="bootstrap"` / `code=Code.fromAsset("../go/dist/<name>")`）
- AgentCore: `aws-cdk-lib/aws-bedrockagentcore` の `Gateway`（`GatewayAuthorizer.usingCustomJwt` + `McpProtocolConfiguration`）+ `GatewayTarget` / `LambdaTargetConfiguration`（Lambda、ツールスキーマ）。L2 で表現できない追加プロパティだけ L1 escape hatch を検討
- Lambda 呼び出し許可: `fn.addPermission`（principal `bedrock-agentcore.amazonaws.com`）
- EventBridge: `CfnSchedule`（`scheduler`, `cron(0 18 * * ? *)` = 03:00 JST）。context `enableSchedule`（既定 `true`）で `State` を `ENABLED`/`DISABLED` 切替。完全手動運用も可
- IAM ロール: KB / Lambda×2 / Gateway / Scheduler（最小権限。`iam.Role` で明示作成）

主要 IAM:
- KB ロール: `bedrock:InvokeModel`(titan-embed) + `s3vectors:*`(対象 bucket/index)
- server Lambda: `bedrock:Retrieve`(KB ARN)
- sync Lambda: `bedrock:IngestKnowledgeBaseDocuments` / `DeleteKnowledgeBaseDocuments`(+ private 時 `secretsmanager:GetSecretValue`)
- Gateway ロール: `lambda:InvokeFunction`(server Lambda)

`CfnOutput`: `gatewayUrl` / `cognitoTokenEndpoint` / `cognitoUserPoolId` / `cognitoM2mClientId`。client secret は CloudFormation Output / `cdk-outputs.json` に出さず、検証時だけ `aws cognito-idp describe-user-pool-client` で取得する

Lambda code は **CDK asset** として扱う。`go/dist/<function>/bootstrap` を `lambda.Code.fromAsset(...)` で参照し、`cdk deploy` が CDK bootstrap bucket へ zip asset をアップロードする。別途 artifact 用 S3 bucket / ECR / 手動 `aws lambda update-function-code` は作らない。

---

## 7. ⚠️ 重要な注意（実装前に必読）

1. **このサービスは新しく、CDK L2 / CloudFormation / API の対応状況が変わる可能性がある。**
   - AgentCore Gateway は CDK L2 を優先する。S3 Vectors は CloudFormation L1 `CfnResource` で `AWS::S3Vectors::VectorBucket` / `AWS::S3Vectors::Index` を作る。CloudFormation リソースタイプ自体が未提供のものだけ `AwsCustomResource`（SDK 直叩きのカスタムリソース）でフォールバックする。
   - **必ず `cdk synth` / `cdk diff` で生成 CloudFormation を確認してから deploy すること。** L2 が生成する `AWS::BedrockAgentCore::*` と、S3 Vectors の `DataType` / `Dimension` / `DistanceMetric` / `MetadataConfiguration` は公式 CDK / CloudFormation ドキュメントを正とする。
2. **Bedrock の Model access 有効化は手動。** コンソールで `amazon.titan-embed-text-v2:0` を有効化（IaC 不可、アカウント単位）。
3. **GitHub REST の anonymous rate limit は 60 req/hour（IP単位）。** Repo数×ファイル数が超えるなら public でも PAT 推奨。
4. **Cognito M2M トークンは既定60分で失効。** `claude mcp add` のヘッダ固定だと401になる。検証は都度トークン再取得 or `mcp-remote` ブリッジ。
5. **S3 Vectors はハイブリッド検索（BM25）非対応。** セマンティックのみ。識別子完全一致が要るならスコープ外（OpenSearch が必要になりコスト復活）。
6. **Secret を CloudFormation テンプレート/出力に平文で残さない配慮。** Cognito client secret は `CfnOutput` に出さない。検証時だけ CLI で取得し、`cdk-outputs.json` やログに残さない。本番化時は SSM/Secrets へ手動マイグレート。

---

## 8. ビルド & デプロイ手順

```bash
# 1. Go テスト + ビルド（arm64 / bootstrap）
cd go && make test build       # dist/{mcp-rag-server,github-sync}/bootstrap を生成

# 2. CDK synth / deploy
cd ../cdk
npm ci
npm run build
npx cdk bootstrap              # 初回のみ（CDK 用の S3 バケット等をアカウント/リージョンに作る）
npx cdk synth                  # TypeScript と生成 CFN の両方を確認
npx cdk diff                   # ← 7-1 の生成 CFN 確認を必ず実施
npx cdk deploy --outputs-file cdk-outputs.json

# 3. 初回フル同期
aws lambda invoke --function-name mcp-rag-sync \
  --payload '{"full":true}' /tmp/out.json --region ap-northeast-1
# CloudWatch Logs /aws/lambda/mcp-rag-sync で投入件数を確認

# 4. 疎通（Bearer取得 → tools/list）
O=cdk-outputs.json; S=McpRagStack          # スタック名に合わせる
SECRET=$(aws cognito-idp describe-user-pool-client \
  --user-pool-id "$(jq -r ".$S.cognitoUserPoolId" $O)" \
  --client-id "$(jq -r ".$S.cognitoM2mClientId" $O)" \
  --query 'UserPoolClient.ClientSecret' --output text --region ap-northeast-1)
TOKEN=$(curl -s -X POST "$(jq -r ".$S.cognitoTokenEndpoint" $O)" \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -u "$(jq -r ".$S.cognitoM2mClientId" $O):${SECRET}" \
  -d 'grant_type=client_credentials&scope=mcp-rag/invoke' | jq -r .access_token)

curl -s "$(jq -r ".$S.gatewayUrl" $O)" \
  -H "Authorization: Bearer ${TOKEN}" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# 5. Claude Code 登録
claude mcp add --transport http mcp-rag \
  "$(jq -r ".$S.gatewayUrl" cdk-outputs.json)" \
  --header "Authorization: Bearer ${TOKEN}"
```

検証: Claude Code で `/mcp` → `rag___search_docs` / `rag___list_repos` が見えること。`search_docs` を `repo` 有り/無しで叩いて結果差分を確認。

### 8.1 Lambda CI/CD

CDK では Lambda の zip を自前で S3 管理しない。CI でもローカルと同じ順番で `make build` → `cdk deploy` を実行し、CDK asset として Lambda code を更新する。

PR の CI:
```yaml
# .github/workflows/ci.yml（概要）
steps:
  - checkout
  - setup-go: { go-version: "1.26.x" }
  - setup-node: { node-version: "22" }
  - run: cd go && make test build
  - run: cd cdk && npm ci && npm run build
  - run: cd cdk && npx cdk synth
```

main / 手動 deploy:
```yaml
# .github/workflows/deploy.yml（概要）
steps:
  - checkout
  - configure-aws-credentials   # GitHub OIDC で deploy role を assume
  - setup-go / setup-node
  - run: cd go && make test build
  - run: cd cdk && npm ci && npm run build
  - run: cd cdk && npx cdk deploy --require-approval never --outputs-file cdk-outputs.json
```

運用ルール:
- `go/dist/`, `cdk.out/`, `cdk-outputs.json`, `.aws-sam/` は commit しない。
- deploy workflow は `main` push か手動実行だけ。PR では `cdk synth` までに留める。
- 学習用途では alias / CodeDeploy canary は不要。必要になったら `lambda.Alias` + `codedeploy.LambdaDeploymentGroup` を追加する。

### 8.2 ローカルデバッグ

全部をローカル再現しない。ローカルで見るのは Lambda handler 周辺まで、AWS マネージド連携は dev stack で見る。

```text
Go unit test
  internal/github, internal/bedrockkb, internal/tools を AWS SDK interface 差し替えでテスト
        │
        ▼
Local event 実行
  go test ./... + go run ./cmd/... --event events/*.json（必要なら実装）
        │
        ▼
SAM local invoke
  make build
  cd cdk && npx cdk synth
  sam local invoke -t cdk.out/McpRagStack.template.json <LambdaLogicalId> -e ../go/events/search_docs.json
        │
        ▼
Dev stack integration
  npx cdk deploy --context enableSchedule=false
  aws lambda invoke / Gateway tools/list / search_docs を実 AWS で確認
```

ローカルテストで完結させる対象:
- `bedrockAgentCoreToolName` の `<target>___<tool>` 分割
- `search_docs` / `list_repos` の dispatch
- GitHub tree/raw 取得、`.md` / `.mdx` フィルタ
- `repo` / `path` / `branch` / `sha` / `url` metadata 生成
- `Retrieve` filter builder

dev stack でしか検証しない対象:
- Cognito JWT と AgentCore Gateway の inbound 認証
- Gateway → Lambda の実 event/context 形状
- Bedrock KB / S3 Vectors の ingest と Retrieve
- EventBridge Scheduler

### 8.3 同期の運用（手動 / 定期）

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
- **定期同期だけで十分なら手動は不要**。逆に **完全に手動運用したいなら** `CfnSchedule` の `State = "DISABLED"`（または該当リソースを作らない）を context `enableSchedule` で切り替えられるようにしておくと楽。
- Repo を `cdk/config.ts` に追加した直後は、`npx cdk deploy` 後に **フル同期を1回手動で**叩くと即反映できる（次回 cron を待たなくてよい）。


---

## 9. 私有 Repo への拡張（後日・差分のみ）

1. GitHub で fine-grained PAT（`Contents: Read`）発行
2. Secrets Manager に `mcp-rag/github-pat`（キー `pat`）作成
3. `cdk/config.ts` を `githubAuthMode: "pat"` に変更 → `npx cdk deploy`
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

学習用途（月数十クエリ・500ファイル想定）で **概ね $0.2〜1.0/月**。支配項は Titan 埋め込み（入力トークン量）と Lambda 実行時間。S3 Vectors のアイドル固定費はほぼゼロ。**OpenSearch Serverless を選ぶと最低 ~$350/月の固定費**が乗るので学習用途では選ばない。不要時は `npx cdk destroy` で一掃可能。
