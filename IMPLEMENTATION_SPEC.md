# 実装指示書 — GitHub Markdown RAG MCP サーバー

> このドキュメントは Claude Code に実装させるためのハンドオフ仕様書です。
> 構成・契約・落とし穴をまとめてあります。着手前に「重要な注意」を必ず読んでください。

---

## 0. このプロジェクトは何か

GitHub 上の複数リポジトリの **Markdown ドキュメントを横断セマンティック検索できる MCP サーバー**を AWS マネージドサービスで構築する。Claude Code / Codex から MCP 経由で `search_docs` / `list_repos` を呼べる状態がゴール。

**学習用途**。最優先は「最小コスト・シンプル・後から私有 Repo に拡張可能」。加えて **AWS CDK v2 / TypeScript を実践で学ぶこと**も目的に含める。可用性 SLA や本番運用は対象外。

### スコープ
- ✅ GitHub Repo の `.md` / `.mdx` を取り込み、横断/Repo 絞り込み検索（公開/非公開とも PAT で取得）
- ✅ 全リソースを **ap-northeast-1（東京）に集約**
- ✅ CDK 一発デプロイ（手動は Bedrock モデルアクセス有効化と GitHub PAT を Secrets Manager に登録のみ）
- ❌ コード本体（`.py`/`.ts` 等）の RAG 化 → **非対象**（LSP + Claude Code 標準機能で足りるため）
- ❌ ハイブリッド検索 / OpenSearch → 非対象（S3 Vectors でセマンティックのみ）
- ❌ リアルタイム同期（Webhook）→ 非対象（cron 日次で十分）

---

## 1. 技術スタック（バージョン固定）

| 要素 | 採用 |
| --- | --- |
| リージョン | `ap-northeast-1` 単一 |
| IaC | **AWS CDK v2 (TypeScript)** `aws-cdk-lib ~> 2.x`（2026-06 時点の最新）/ Node.js 22 LTS / TypeScript 5.x。**部品選定方針: L2 があれば L2、無ければ型つき L1（`Cfn*`）、それも無ければ生の `CfnResource`（最終手段）。** `package-lock.json` を commit すること |
| Lambda ランタイム | **Python 3.13** → `runtime=PYTHON_3_13` / `arm64` / handler `<module>.handler`。AWS SDK は **boto3**（Lambda 同梱）、GitHub REST は **`urllib3`**（boto3 が内部依存で Lambda に同梱済み。リトライ/接続使い回しを `Retry` 設定で）。**追加依存ゼロなので Lambda は素の `Code.fromAsset` で同梱（Docker bundling 不要）**。依存は `pyproject.toml`（`uv` 管理）で固定 |
| ベクトルストア | **Amazon S3 Vectors**（`S3_VECTORS`、1024次元、cosine） |
| Knowledge Base データソース | **S3**（普通の S3 バケットをミラーにして KB に自動増分取り込みさせる。GitHub ネイティブコネクタは無いので S3 経由） |
| 埋め込みモデル | Titan Text Embeddings V2 `amazon.titan-embed-text-v2:0`（1024次元） |
| Inbound 認証 | **AWS IAM (SigV4)**（呼び出し側 IAM に `bedrock-agentcore:InvokeGateway`。ローカルは `mcp-proxy-for-aws` が `aws sso login` の資格で署名。Cognito は使わない） |
| GitHub 認証 | **常に PAT**（fine-grained, `Contents: Read`）を Secrets Manager に保存。匿名モードは無し。認証は差し替え可能に作り、**GitHub App は将来オプション** |
| 同期トリガ | EventBridge Scheduler（日次 cron） |

---

## 2. アーキテクチャ

```
[Claude Code / Codex]
   │  (ローカルの mcp-proxy-for-aws が aws sso login の資格で SigV4 署名)
   ▼
AgentCore Gateway (MCP Streamable HTTP, JSON-RPC 2.0)
   │  Inbound: AWS IAM (SigV4, bedrock-agentcore:InvokeGateway)   Outbound: Gateway IAM Role
   ▼
Lambda: mcp-rag-server (Python arm64)
   │  1. bedrock-agent-runtime:Retrieve (filter: repo == <owner/name>) でヒットチャンク取得
   │  2. (repo,path) で重複排除 → 上位ファイルを確定
   │  3. ① S3 ミラーから path 指定で md 全文を GET（Parent Document Retrieval）
   ▼
Bedrock Knowledge Base (S3 Vectors index, S3 data source)
   ▲
   │  StartIngestionJob（KB が ① の差分だけ自動でチャンク+埋め込み）
   │
① 普通の S3 バケット（md ミラー + <path>.metadata.json + manifest.json）
   ▲
   │  変更ファイルだけ PutObject / 消えたファイルは DeleteObject
Lambda: github-sync (Python arm64)  ◀── EventBridge Scheduler (daily)
   │  GitHub REST (常に PAT via Secrets Manager / urllib3)
   ▼
github.com
```

ポイント: 検索が見る `② S3 Vectors`（ベクトル）と、取り込み用の `① 普通の S3`（md 生テキスト）は**別物**。① は「KB への取り込み入力」と「検索時の全文取得元」を兼ねる。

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
      "top_k": { "type": "number", "description": "返すファイル数。既定 5" }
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

`search_docs` は **Parent Document Retrieval**（チャンクで探し、ファイル全文で返す）。戻り値:
```json
{ "results": [{
    "repo": "owner/name", "path": "docs/x.md",
    "url": "https://github.com/owner/name/blob/<sha>/docs/x.md",
    "score": 0.83,
    "text": "...（md 全文。大きすぎる時はヒット見出しの節だけ）...",
    "truncated": false, "bytes": 5120, "total_bytes": 5120
  }],
  "count": 3, "filter": "owner/name" }
```
- `top_k` は「返す**ファイル**数」。内部では `Retrieve` でチャンクを多め（例 `top_k × 3`）に取り、`(repo,path)` で重複排除、ファイルのスコア＝そのファイル内ベストチャンクのスコア、上位 `top_k` ファイルを確定する。
- `text` は ① S3 ミラーから path 指定で取った **md 全文**。
- **巨大ファイルの扱い（安全弁）**: 1ファイル上限（例 128KB）と応答合計上限を超える時は、ヒットした見出しセクション（直近 `#`/`##` 区切り）だけ返し、`truncated:true` ＋ `url` を付ける。エラーにはしない（部分結果＞エラー）。普通の md は超えないので体感は常に全文。

---

## 4. 実装上の「契約」— ここを外すと動かない

### 4.1 AgentCore Gateway → Lambda 呼び出し契約
- Claude Code / Codex → AgentCore Gateway は **MCP Streamable HTTP**。レスポンス content-type として `text/event-stream` はあり得るが、旧 SSE transport 前提では設計しない。
- `event` には **inputSchema の properties が平坦に展開された JSON** が入る（`{"query": "...", "repo": "...", "top_k": 5}`）。
- 呼ばれたツール名は **`context.client_context.custom["bedrockAgentCoreToolName"]`** に入る。形式は **`<target_name>___<tool_name>`**（アンダースコア **3つ** 区切り）。
- **ツール名のガードは必須**（欠落/区切り無しでも落とさない。`split` ではなく `partition` を使い、`IndexError`/`KeyError` を出さない）:
  ```python
  cc = getattr(context, "client_context", None)
  raw = (getattr(cc, "custom", None) or {}).get("bedrockAgentCoreToolName", "")
  _, sep, tool = raw.partition("___")
  if not sep or not tool:
      return {"error": f"unresolved tool name: {raw!r}"}
  ```
  - pytest で「名前なし」「区切り無しの不正名」の2ケースを必ずテスト（`python/tests/test_dispatch.py`）。
- 戻り値は **valid JSON（dict）を返せば Gateway が MCP レスポンスに自動ラップする**。`content` ブロック整形は不要。
  - フォールバック: もし Claude Code 側で表示が崩れたら `{"content":[{"type":"text","text":"<json文字列>"}]}` 形式に変える。

### 4.2 Retrieve API + メタデータフィルタ + 全文取得（PDR）
- SDK: boto3 `bedrock-agent-runtime` クライアントの `retrieve`。
- `repo` 絞り込みは `retrievalConfiguration.vectorSearchConfiguration.filter` に `equals`:
  ```python
  client.retrieve(
      knowledgeBaseId=kb_id,
      retrievalQuery={"text": query},
      retrievalConfiguration={
          "vectorSearchConfiguration": {
              "filter": {"equals": {"key": "repo", "value": repo}},
          },
      },
  )
  ```
- 取得したチャンクの metadata（`repo` / `path` / `url`）で `(repo,path)` 重複排除 → 上位 `top_k` ファイル確定 → ① S3 ミラーから `s3://<bucket>/<owner>/<name>/<path>` を `GetObject` して全文を返す。
- **`RetrieveAndGenerate` は使わない**（クライアント側 LLM と二重生成になる）。`Retrieve` のみ。

### 4.3 KB への取り込み（github-sync 側 = S3 データソース）
- github-sync は **GitHub の `.md`/`.mdx` を ① 普通の S3 バケットにミラー**する。KB は ① を見て差分だけ取り込む（自動増分）。本文を直接 KB に渡す IN_LINE 方式は使わない。
- **差分判定**: GitHub tree API（`recursive=1`、1リクエスト）が各ファイルの **blob sha** を返す。① に1個だけ置く **`manifest.json`（`{ "<owner>/<name>/<path>": "<blob sha>" }`）** を `GetObject` で一括ロードし、メモリ内で突き合わせ。違う/新規のファイルだけ本文を取得して `PutObject`、消えたファイルは `DeleteObject`、最後に `manifest.json` を書き戻す。**ファイルごとの HeadObject はしない**（件数に比例して重くなるため）。
- **メタデータ**: S3 データソースは各ドキュメントの隣に **`<path>.metadata.json`** を置くとフィルタ用属性になる。`{ "metadataAttributes": { "repo": "owner/name", "path": "...", "branch": "...", "sha": "...", "url": "..." } }` を本文と一緒に PutObject する。`repo` でのフィルタはこれで効く。
- S3 キーは `<owner>/<name>/<path>` で repo ごとに prefix 分け（複数 repo が混ざらない）。
- **同期の合図**: ミラー更新後に `bedrock-agent:StartIngestionJob`（KB + dataSourceId）を1回呼ぶ。KB が ① の差分（追加/変更/削除）だけをチャンク+埋め込みして ② S3 Vectors を更新する。**1データソースにつき同時実行は1ジョブ**まで。

---

## 5. リポジトリ構成

```
.
├── python/
│   ├── functions/
│   │   ├── mcp_rag_server/handler.py   # Gateway target: search_docs / list_repos ディスパッチ
│   │   └── github_sync/handler.py      # Scheduler起動: GitHub→S3ミラー→StartIngestionJob
│   ├── src/mcp_rag/                 # 共有ロジック（両 handler から import）
│   │   ├── bedrockkb/retrieve.py    # Retrieve ラッパ + filter builder + PDR(全文取得)
│   │   ├── bedrockkb/sync.py        # S3 ミラー書き込み + manifest 差分 + StartIngestionJob
│   │   ├── github/client.py         # GitHub REST (urllib3, 常に PAT。認証は差し替え可能)
│   │   └── tools/dispatch.py        # tool 名 partition + ハンドラ
│   ├── tests/                       # pytest（boto3 は botocore Stubber で差し替え）
│   ├── events/                      # local invoke 用 JSON（search_docs / full sync）
│   ├── pyproject.toml               # 依存: boto3 / urllib3 / pytest（uv 管理）
│   └── Makefile                     # test / package / local-invoke
├── cdk/
│   ├── bin/app.ts                  # CDK App エントリ
│   ├── lib/mcp-rag-stack.ts        # スタック定義（S3 Vectors / S3ミラー / KB / Lambda / Gateway）
│   ├── config.ts                   # repos を編集（PAT は Secrets Manager 側）
│   ├── cdk.json
│   └── package.json  tsconfig.json
└── .github/workflows/
    ├── ci.yml                      # pytest + npm build + cdk synth
    └── deploy.yml                  # main/manual で cdk deploy
```

`cdk/config.ts` 例:
```ts
export const config = {
  project: "mcp-rag",
  region: "ap-northeast-1",
  repos: [
    { owner: "your-org", name: "design-docs",    branch: "main" },
    { owner: "your-org", name: "infra-handbook", branch: "main" },
  ],
} as const;
```

---

## 6. CDK で作るリソース

- S3 Vectors（**型つき L1 `aws-cdk-lib/aws-s3vectors`**）: `CfnVectorBucket` / `CfnIndex`
  - 1024次元 / float32 / cosine、`NonFilterableMetadataKeys = ["AMAZON_BEDROCK_TEXT","AMAZON_BEDROCK_METADATA"]`
- S3 ミラーバケット（**L2 `s3.Bucket`**）: github-sync が md / `<path>.metadata.json` / `manifest.json` を置く置き場。KB データソースの取り込み元。
- Bedrock KB: `CfnKnowledgeBase`（`storageConfiguration.type="S3_VECTORS"`）
- データソース: `CfnDataSource`（`dataSourceConfiguration.type="S3"`, `s3Configuration.bucketArn = ミラーバケット`）
- Lambda × 2: **素の `lambda.Function`**（`runtime=PYTHON_3_13` / `architecture=ARM_64` / `handler="handler.handler"` / `code=Code.fromAsset("../python")`）。urllib3 のみで追加依存ゼロなので **bundling/Docker 不要**
- AgentCore: `aws-cdk-lib/aws-bedrockagentcore` の `Gateway`（**inbound = AWS IAM(SigV4)**, `protocolType=MCP`）+ `GatewayTarget` / `LambdaTargetConfiguration`（Lambda、ツールスキーマ）。L2 で表現できない追加プロパティだけ L1 escape hatch を検討
- Lambda 呼び出し許可: `fn.addPermission`（principal `bedrock-agentcore.amazonaws.com`）
- EventBridge: `CfnSchedule`（`scheduler`, `cron(0 18 * * ? *)` = 03:00 JST）。context `enableSchedule`（既定 `true`）で `State` を `ENABLED`/`DISABLED` 切替。完全手動運用も可
- IAM ロール: KB / Lambda×2 / Gateway / Scheduler（最小権限。`iam.Role` で明示作成）

主要 IAM:
- KB ロール: `bedrock:InvokeModel`(titan-embed) + `s3vectors:*`(対象 bucket/index) + `s3:GetObject`/`s3:ListBucket`(ミラーバケット)
- server Lambda: `bedrock:Retrieve`(KB ARN) + `s3:GetObject`(ミラーバケット ← PDR 全文取得)
- sync Lambda: `s3:PutObject`/`s3:DeleteObject`/`s3:ListBucket`(ミラーバケット) + `bedrock:StartIngestionJob`(KB/dataSource) + `secretsmanager:GetSecretValue`(GitHub PAT)
- Gateway ロール: `lambda:InvokeFunction`(server Lambda)
- **呼び出し側（あなた）の IAM**: `bedrock-agentcore:InvokeGateway`(対象 gateway ARN)。`aws sso login` で使う role/user に付与

`CfnOutput`: `gatewayUrl` / `gatewayArn` / `region` / `knowledgeBaseId` / `mirrorBucketName`。**Cognito 関連の出力やシークレットは無い**（IAM 認証なので）。

Lambda code は **CDK asset** として扱う。`python/` を `Code.fromAsset` で参照し、`cdk deploy` が zip asset を CDK bootstrap bucket へアップロードする（追加依存ゼロなので Docker bundling 不要）。別途 artifact 用 S3 bucket / ECR / 手動 `aws lambda update-function-code` は作らない。

---

## 7. ⚠️ 重要な注意（実装前に必読）

1. **このサービスは新しく、CDK L2 / CloudFormation / API の対応状況が変わる可能性がある。**
   - 部品選定は「L2 があれば L2、無ければ型つき L1、それも無ければ生 `CfnResource`」。AgentCore Gateway は CDK L2（`aws-cdk-lib/aws-bedrockagentcore`）、S3 Vectors は型つき L1（`aws-cdk-lib/aws-s3vectors` の `CfnVectorBucket`/`CfnIndex`）を使う。AgentCore は stable 取り込み済みか alpha（`@aws-cdk/aws-bedrock-agentcore-alpha`）か、実際のクラス名を着手前に1回確認する。
   - **必ず `cdk synth` / `cdk diff` で生成 CloudFormation を確認してから deploy すること。** プロパティ名は公式 CDK / CloudFormation ドキュメントを正とする。
2. **Bedrock の Model access 有効化は手動。** コンソールで `amazon.titan-embed-text-v2:0` を有効化（IaC 不可、アカウント単位）。**初回取り込み前に有効化を確認**（無効だと無言でゼロ件ベクトルになり得る）。
3. **GitHub は常に PAT。** fine-grained PAT（`Contents: Read`）を Secrets Manager に入れる。PAT があれば rate limit は 5000 req/hour なので初回の大量取り込みでも枠の心配は無い（匿名 60/hour 問題は発生しない）。
4. **入場は AWS IAM(SigV4)。** Cognito もトークン期限も無い。`aws sso login` の資格がそのまま入場資格（ローカルは `mcp-proxy-for-aws` が署名）。呼び出し側 IAM に `bedrock-agentcore:InvokeGateway` が要る。
5. **S3 Vectors はハイブリッド検索（BM25）非対応。** セマンティックのみ。字句一致をどうしても足したい場合の現実解は「Retrieve 結果を text のキーワード一致で再ランク（追加インフラ不要）」。真の BM25 は OpenSearch 案件でコスト復活するため非対象。
6. **シークレットは Secrets Manager に。** GitHub PAT（将来は GitHub App の秘密鍵）を入れ、`CfnOutput` やログに平文を残さない。IAM 認証にしたので Cognito client secret 自体が存在しない。

---

## 8. ビルド & デプロイ手順

```bash
# 1. Python テスト（追加依存ゼロなので bundling/Docker は不要）
cd python && uv sync && uv run pytest

# 2. 事前: GitHub PAT を Secrets Manager に登録（初回のみ・手動）
aws secretsmanager create-secret --name mcp-rag/github-pat \
  --secret-string '{"pat":"github_pat_xxx"}' --region ap-northeast-1

# 3. CDK synth / deploy
cd ../cdk
npm ci
npm run build
npx cdk bootstrap              # 初回のみ（CDK 用の S3 バケット等をアカウント/リージョンに作る）
npx cdk synth                  # TypeScript と生成 CFN の両方を確認
npx cdk diff                   # ← 7-1 の生成 CFN 確認を必ず実施
npx cdk deploy --outputs-file cdk-outputs.json

# 4. 初回フル同期（GitHub→S3ミラー→StartIngestionJob）
aws lambda invoke --function-name mcp-rag-sync \
  --payload '{"full":true}' --cli-binary-format raw-in-base64-out \
  /tmp/out.json --region ap-northeast-1
cat /tmp/out.json   # {"put":N,"deleted":M,"skipped":K,"ingestionJobId":"..."}

# 5. 疎通（IAM 署名で tools/list）— mcp-proxy-for-aws か awscurl で SigV4 署名して叩く
#    例: awscurl（aws sso login 済みの資格で署名）
O=cdk-outputs.json; S=McpRagStack
awscurl --service bedrock-agentcore --region ap-northeast-1 \
  -X POST "$(jq -r ".$S.gatewayUrl" $O)" \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Claude Code 登録は、Bearer ヘッダ固定ではなく **`.mcp.json` に `mcp-proxy-for-aws` を噛ませて Gateway を指す**（`aws sso login` の資格で SigV4 署名される）。`mcp-proxy-for-aws` に Gateway URL とサービス名 `bedrock-agentcore` を渡せるか、組む時に1点だけ確認する。

検証: Claude Code で `/mcp` → `rag___search_docs` / `rag___list_repos` が見えること。`search_docs` を `repo` 有り/無しで叩いて結果差分（ファイル全文が返ること、permalink が付くこと）を確認。

### 8.1 Lambda CI/CD

CDK では Lambda の zip を自前で S3 管理しない。CI でもローカルと同じ順番で `pytest` → `cdk deploy` を実行し、CDK asset として Lambda code を更新する。**追加依存ゼロ（urllib3 のみ）なので bundling 用の Docker は不要**。

PR の CI:
```yaml
# .github/workflows/ci.yml（概要）
steps:
  - checkout
  - setup-python: { python-version: "3.13" }
  - setup-node: { node-version: "22" }
  - run: cd python && pipx install uv && uv sync && uv run pytest
  - run: cd cdk && npm ci && npm run build
  - run: cd cdk && npx cdk synth
```

main / 手動 deploy:
```yaml
# .github/workflows/deploy.yml（概要）
steps:
  - checkout
  - configure-aws-credentials   # GitHub OIDC で deploy role を assume
  - setup-python / setup-node
  - run: cd python && pipx install uv && uv sync && uv run pytest
  - run: cd cdk && npm ci && npm run build
  - run: cd cdk && npx cdk deploy --require-approval never --outputs-file cdk-outputs.json
```

運用ルール:
- `python/.venv/`, `**/__pycache__/`, `cdk.out/`, `cdk-outputs.json`, `.aws-sam/` は commit しない。
- deploy workflow は `main` push か手動実行だけ。PR では `cdk synth` までに留める。
- 学習用途では alias / CodeDeploy canary は不要。必要になったら `lambda.Alias` + `codedeploy.LambdaDeploymentGroup` を追加する。

### 8.2 ローカルデバッグ

全部をローカル再現しない。ローカルで見るのは Lambda handler 周辺まで、AWS マネージド連携は dev stack で見る。

```text
pytest unit test
  mcp_rag/github, mcp_rag/bedrockkb, mcp_rag/tools を botocore Stubber / モックで差し替えてテスト
        │
        ▼
Local event 実行
  uv run pytest + python -m mcp_rag.<handler> --event events/*.json（必要なら実装）
        │
        ▼
SAM local invoke
  cd cdk && npx cdk synth
  sam local invoke -t cdk.out/McpRagStack.template.json <LambdaLogicalId> -e ../python/events/search_docs.json
        │
        ▼
Dev stack integration
  npx cdk deploy --context enableSchedule=false
  aws lambda invoke / Gateway tools/list / search_docs を実 AWS で確認
```

ローカルテストで完結させる対象:
- `bedrockAgentCoreToolName` の `<target>___<tool>` 分割（partition）＋**名前なし/不正名の2ケース**
- `search_docs` / `list_repos` の dispatch、PDR の重複排除（チャンク→ファイル集約）
- GitHub tree 取得＋本文取得（urllib3, PAT）、`.md` / `.mdx` フィルタ
- `manifest.json` 差分（変更/新規/削除の振り分け）
- `<path>.metadata.json` 生成（`repo` / `path` / `branch` / `sha` / `url`）
- `Retrieve` filter builder

dev stack でしか検証しない対象:
- AgentCore Gateway の IAM(SigV4) inbound 認証
- Gateway → Lambda の実 event/context 形状
- S3 ミラー → KB 同期（`StartIngestionJob`）と Retrieve
- EventBridge Scheduler

### 8.3 同期の運用（手動 / 定期）

`github-sync` Lambda は **EventBridge Scheduler（定期）と手動の両方**から起動できる。同じ Lambda が両方の入口。Phase 1 では同じコードをローカル CLI としても動かす。

**手動同期（いつでも実行可）**
```bash
# フル同期（全 Markdown を再走査して S3 ミラーを作り直す。初回 & 構成変更時）
aws lambda invoke --function-name mcp-rag-sync \
  --payload '{"full":true}'  --cli-binary-format raw-in-base64-out \
  /tmp/out.json --region ap-northeast-1

# 増分同期（manifest と blob sha を比較し、変わったファイルだけ S3 更新）
aws lambda invoke --function-name mcp-rag-sync \
  --payload '{"full":false}' --cli-binary-format raw-in-base64-out \
  /tmp/out.json --region ap-northeast-1

cat /tmp/out.json   # {"put":N,"deleted":M,"skipped":K,"ingestionJobId":"..."} を返す想定
```
- マネジメントコンソールからでも Lambda の **Test** ボタンに `{"full":true}` を入れれば同じ。
- `full` フラグは `github_sync/handler.py` 側で解釈（`true`=全件ミラーし直し、`false`=manifest の sha 差分のみ）。どちらの場合も最後に `StartIngestionJob` を呼び、KB 側は常に差分取り込み。
- **定期同期だけで十分なら手動は不要**。逆に **完全に手動運用したいなら** `CfnSchedule` の `State = "DISABLED"`（または該当リソースを作らない）を context `enableSchedule` で切り替えられるようにしておくと楽。
- Repo を `cdk/config.ts` に追加した直後は、`npx cdk deploy` 後に **フル同期を1回手動で**叩くと即反映できる（次回 cron を待たなくてよい）。

---

## 9. 私有 Repo / GitHub App（後日・差分のみ）

- **私有 Repo**: 本仕様は最初から常に PAT なので、PAT の見える範囲に私有 Repo が含まれていれば**追加実装なしで取り込める**。`cdk/config.ts` の `repos` に足して再同期するだけ。検索ロジック・KB・Gateway は変更不要。
- **GitHub App（セキュリティ要件が出た場合）**: PAT が使えない場合の将来オプション。GitHub App は組織所有・短命トークン（1時間）・リポジトリ単位の権限で、PAT より安全。変わるのは `github/client.py` の**認証ヘッダの作り方だけ**（秘密鍵を Secrets Manager に入れ、起動時に JWT→installation token を取得）。tree 取得・本文取得・S3 ミラー・KB 同期は一切変わらないので、認証を差し替え可能な箱に閉じ込めておく。AWS 側に専用のマネージド連携は不要（CodeConnections は CI/CD ソース用で本用途には合わない）。

---

## 10. やらないこと（Anti-goals）

- AgentCore を us-east-1、KB を東京に分割 → 東京GA済みなので無意味（クロスリージョン課金/遅延だけ増える）
- Web Crawler コネクタで github.com を直接クロール → rate limit / 規約 / メタデータ貧弱
- `RetrieveAndGenerate` を Lambda から呼ぶ → クライアント LLM と二重生成
- Cognito / OAuth トークン方式 → ひとり利用には IAM(SigV4) の方がシンプル（部品も期限管理も消える）
- 初期から Webhook 連携 → 学習用途には過剰、cron で十分
- コード本体の RAG 化 → LSP + Claude Code 標準機能を使う
- IN_LINE 直接投入で増分を自前管理 → S3 データソースの自動増分に任せる

---

## 11. コスト感（参考）

学習用途（月数十クエリ・500ファイル想定）で **概ね $0.2〜1.0/月**。支配項は Titan 埋め込み（入力トークン量）と Lambda 実行時間。**S3 データソースの自動増分により、変わっていない日は再埋め込みが走らず埋め込みコストはほぼゼロ**。① S3 ミラーのストレージは .md 数百個で月1円未満、② S3 Vectors のアイドル固定費もほぼゼロ。**OpenSearch Serverless を選ぶと最低 ~$350/月の固定費**が乗るので学習用途では選ばない。不要時は `npx cdk destroy` で一掃可能。
```
