# AWS アーキテクチャ — 開発フェーズ別ガイド

GitHub Markdown RAG MCP サーバーを **4 フェーズ**に分けて作る。
各フェーズで「何を建てるか」「この時点で何ができるか」「どう確認するか」を図つきで示す。

採用方針（office-hours / eng-review で確定）:
- **Approach A**: 最終構成は変えず、作る順番を段階化する。
- 最初の未知数（S3 Vectors の検索品質）より先に **AgentCore Gateway を早く触る**ことを優先。
- スコープは MCP ツール 2 個（`search_docs` / `list_repos`）に固定。

---

## 全体像（最終形 = Phase 3 完了時）

```
[Claude Code / Codex]
       │  Authorization: Bearer <JWT (Cognito M2M)>
       ▼
  AgentCore Gateway  (MCP Streamable HTTP / JSON-RPC)
       │  inbound: CUSTOM_JWT (Cognito)
       │  outbound: Gateway IAM Role
       ▼
  Lambda: mcp-rag-server  (Go / arm64)
       │  bedrock-agent-runtime:Retrieve  (filter: repo == owner/name)
       ▼
  Bedrock Knowledge Base
       │  vector store = S3 Vectors (1024次元 / cosine)
       │  data source  = CUSTOM (直接 ingest)
       ▲
       │  IngestKnowledgeBaseDocuments (IN_LINE + metadata)
  Lambda: github-sync  (Go / arm64)  ◀── EventBridge Scheduler (日次 cron)
       │  GitHub REST (public=anonymous / private=PAT)
       ▼
   github.com
```

注: レスポンス content-type として `text/event-stream` はあり得るが、旧 SSE transport 前提ではなく MCP Streamable HTTP として扱う。

リージョンは `ap-northeast-1`（東京）単一。AgentCore Gateway・S3 Vectors とも東京 GA 済み。

---

## フェーズ一覧（増分が一目でわかる表）

| Phase | 追加される AWS リソース | 同期の入口 | この時点でできること |
|------|------------------------|-----------|---------------------|
| 0 | S3 Vectors / Bedrock KB / CUSTOM data source / Cognito / **server Lambda** / **AgentCore Gateway** | なし | 箱は全部建つ。中身（doc）は空 |
| 1 | （新規リソースなし） | **ローカル CLI** | GitHub の .md を KB に投入できる |
| 2 | （新規リソースなし。Lambda にロジック実装） | ローカル CLI | **Claude Code から検索できる** |
| 3 | **github-sync Lambda** / **EventBridge Scheduler** | Lambda（手動 + 日次） | 同期が自動化され set-and-forget |

ポイント: **Phase 0 で Gateway まで建ててしまう**ので、Gateway には早い段階で触れる。
sync の Lambda 化（github-sync）と cron だけを最後（Phase 3）に回す。

---

## Phase 0 — CDK 土台

**目的**: 検索の「器」を一括で建てる。doc はまだ入れない。

**建てる AWS リソース**
- **S3 Vectors**（CloudFormation L1 `CfnResource`）: vector bucket / index（1024次元・float32・cosine）
- **Bedrock Knowledge Base**: `storage_configuration.type = "S3_VECTORS"`
- **CUSTOM データソース**: GitHub ネイティブコネクタは無いので CUSTOM
- **Cognito**: User Pool / Resource Server(scope `invoke`) / M2M App Client(client_credentials)
- **Lambda `mcp-rag-server`**: 箱だけデプロイ（中身は Phase 2 で実装）
- **AgentCore Gateway**: CDK L2 `Gateway` / `GatewayTarget` + Lambda target（CUSTOM_JWT / MCP）
- 各 IAM ロール（KB / Lambda / Gateway、最小権限）

**手動が必要な作業（IaC 不可）**
- Bedrock コンソールで `amazon.titan-embed-text-v2:0` の **Model access を有効化**（アカウント単位）

```
CDK deploy で建つもの（まだ doc は空）

   Cognito ──(JWT発行)──┐
                        ▼
   [AgentCore Gateway] ──> [mcp-rag-server Lambda(空)]
                                      │ (Retrieve権限だけ持つ)
                                      ▼
                          [Bedrock KB] ── [S3 Vectors index(空)]
                                ▲
                          [CUSTOM data source]   ← ここに後で流し込む
```

**完了の確認**
- `npx cdk deploy` がエラーなく完了
- `cdk-outputs.json`（`--outputs-file`）に `gatewayUrl` / `cognitoTokenEndpoint` / `cognitoUserPoolId` / clientId が出る（client secret は出さない）
- ⚠️ deploy 前に必ず `cdk diff` / `cdk synth` で生成 CloudFormation を確認する
  （AgentCore は CDK L2、S3 Vectors は CloudFormation L1。プロパティ名は CDK / CFN ドキュメントを正とする）

---

## Phase 1 — ローカル CLI で初回 ingest

**目的**: GitHub の Markdown を KB に流し込む。**この段階は Lambda を使わず、自分の PC から実行**する。

**新規 AWS リソース**: なし（Phase 0 の KB / data source をそのまま使う）

**やること**
- `go/cmd/github-sync` を **ローカル CLI** として実装
- GitHub tree API で対象 repo の `.md` / `.mdx` を収集
- `IngestKnowledgeBaseDocuments`（`sourceType = IN_LINE`）で本文を直接投入
  - metadata: `repo` / `path` / `branch` / `sha` / `url`（すべて STRING）
  - `customDocumentIdentifier.id = "<repo>#<path>"` で冪等（再実行しても重複しない）
- 自分の AWS 認証情報（`~/.aws/...`）で laptop から叩く

```
[あなたの PC]
   go run ./cmd/github-sync   (ローカル実行)
        │  GitHub tree/raw
        ▼
   github.com (.md 収集)
        │  IngestKnowledgeBaseDocuments (IN_LINE + metadata)
        ▼
   [Bedrock KB] ──(自動で埋め込み生成: Titan)──> [S3 Vectors index]
```

**完了の確認**
- CLI が `{ingested:N, ...}` を返す
- S3 Vectors index にベクトルが入る（件数が 0 でない）

**未決の論点（明日決める）**: 初回 500 件規模の並列投入は throttle 注意（Ingest はアカウント
合計 10 並列・25件/call）。セマフォ + バッチ + バックオフを入れるか、最初は逐次で通すか → A3。

---

## Phase 2 — 検索 Lambda + Gateway 疎通（ここで MCP が動く）

**目的**: Claude Code から MCP 経由で検索できる状態にする。**ここが「動いた！」の瞬間**。

**新規 AWS リソース**: なし（Phase 0 の Lambda にロジックを実装してデプロイ）

**やること**
- `go/cmd/mcp-rag-server` に 2 ツールを実装
  - `search_docs`: `bedrock-agent-runtime:Retrieve` + `repo` equals フィルタ
  - `list_repos`: インデックス済み repo 一覧
  - 呼ばれたツール名は `context.ClientContext.Custom["bedrockAgentCoreToolName"]`
    （`<target>___<tool>` 形式）を分割して判定
  - `RetrieveAndGenerate` は使わない（クライアント側 LLM と二重生成になる）。`Retrieve` のみ
- Claude Code に登録（Cognito の token 供給方法は A2 で明日決定）

```
[Claude Code]
   │  tools/list, tools/call (JSON-RPC)
   │  Authorization: Bearer <JWT>
   ▼
[AgentCore Gateway] ──> [mcp-rag-server Lambda]
                              │  Retrieve(query, filter: repo==owner/name)
                              ▼
                        [Bedrock KB] ── [S3 Vectors]
                              │
                              ▼
                  results[] (repo / path / url / score / text)
```

**完了の確認**
- Claude Code の `/mcp` に `rag___search_docs` / `rag___list_repos` が見える
- `search_docs` を `repo` 指定 あり / なし で叩いて結果差分が出る
- 各結果に GitHub permalink が付く

**デバッグの保険**: 検索結果が変なときは、ローカルから `Retrieve` を直叩きして
「RAG が悪い / Gateway 設定が悪い」を 10 分で切り分けられる（ステージ化はしない、保険）。

**未決の論点（明日決める）**: Cognito token の 60 分失効を Claude Code 側でどう吸収するか
（極小ローカルプロキシ自作 か 手動再取得か）→ A2。tool 名欠落時の panic ガード → A4。

---

## Phase 3 — sync の Lambda 化 + 日次自動同期

**目的**: Phase 1 のローカル CLI を Lambda に昇格し、毎日勝手に同期されるようにする。

**新規 AWS リソース**
- **Lambda `github-sync`**: Phase 1 の `internal/*` をそのまま再利用して Lambda 化
- **EventBridge Scheduler**: `cron(0 18 * * ? *)` = 03:00 JST
  - context `enableSchedule`（既定 true）で ENABLED / DISABLED を切替。完全手動運用も可
- private 拡張時のみ: Secrets Manager（GitHub PAT）+ sync Lambda に `secretsmanager:GetSecretValue`

```
EventBridge Scheduler (日次 03:00 JST)
        │  または手動 invoke ({"full":true/false})
        ▼
[github-sync Lambda]
        │  GitHub REST (public=anonymous / private=PAT)
        │  IngestKnowledgeBaseDocuments / DeleteKnowledgeBaseDocuments
        ▼
   [Bedrock KB] ── [S3 Vectors]
```

**完了の確認**
- 手動 `aws lambda invoke ... github-sync` で `{ingested, deleted, skipped}` が返る
- 翌朝の cron 後、CloudWatch Logs で投入件数を確認
- repo を `cdk/config.ts` に足したら、`npx cdk deploy` 後にフル同期を 1 回手動で叩けば即反映

---

## private Repo への拡張（後日・差分のみ）

利用前提は **GitHub Enterprise 内・社内アカウント保有者は全 repo 閲覧可（フラットアクセス）**。
この前提では検索時の per-repo ACL は不要で、**検索ロジックは一切変えない**。

唯一の守りどころは **MCP 認証情報そのもの**（Cognito client secret / 該当 IAM 権限）を
社外に出さないこと。private 化で変わるのは GitHub クライアントの認証ヘッダだけ。

手順:
1. GitHub で fine-grained PAT（`Contents: Read`）発行
2. Secrets Manager に保存
3. `cdk/config.ts` を `githubAuthMode: "pat"` に → `npx cdk deploy`
4. 再同期

---

## コスト感（参考）

学習用途（月数十クエリ・500 ファイル想定）で **概ね $0.2〜1.0/月**。
支配項は Titan 埋め込み（入力トークン量）と Lambda 実行時間。S3 Vectors のアイドル固定費はほぼゼロ。
（OpenSearch Serverless を選ぶと最低 ~$350/月の固定費が乗るので学習用途では選ばない。）
不要時は `npx cdk destroy` で一掃可能。
