# AWS アーキテクチャ — 開発フェーズ別ガイド

GitHub Markdown RAG MCP サーバーを **4 フェーズ**に分けて作る。
各フェーズで「何を建てるか」「この時点で何ができるか」「どう確認するか」を図つきで示す。

採用方針（office-hours / eng-review で確定）:
- **Approach A**: 最終構成は変えず、作る順番を段階化する。
- 最初の未知数（S3 Vectors の検索品質）より先に **AgentCore Gateway を早く触る**ことを優先。
- スコープは MCP ツール 2 個（`search_docs` / `list_repos`）に固定。

eng-review で確定した主な設計（詳細は `IMPLEMENTATION_SPEC.md`）:
- 取り込みは **S3 データソース**（普通の S3 にミラー → KB が自動増分取り込み）。IN_LINE 直接投入は使わない。
- 検索は **Parent Document Retrieval**（チャンクで探し、ファイル全文で返す）。
- 入場は **AWS IAM(SigV4)**（Cognito 廃止。`aws sso login` ＋ `mcp-proxy-for-aws`）。
- GitHub は **常に PAT**（Secrets Manager）。HTTP は **urllib3**。

---

## 全体像（最終形 = Phase 3 完了時）

```
[Claude Code / Codex]
       │  (ローカルの mcp-proxy-for-aws が aws sso login の資格で SigV4 署名)
       ▼
  AgentCore Gateway  (MCP Streamable HTTP / JSON-RPC)
       │  inbound: AWS IAM (SigV4, bedrock-agentcore:InvokeGateway)
       │  outbound: Gateway IAM Role
       ▼
  Lambda: mcp-rag-server  (Python / arm64)
       │  Retrieve(filter: repo) → (repo,path)で重複排除 → ①から全文GET
       ▼
  Bedrock Knowledge Base
       │  vector store = ② S3 Vectors (1024次元 / cosine)
       │  data source  = ① S3（普通のバケットをミラー、自動増分）
       ▲
       │  StartIngestionJob（KB が ① の差分だけ埋め込み）
  ① 普通の S3（md ミラー + <path>.metadata.json + manifest.json）
       ▲
       │  変更ファイルだけ Put / 消えたら Delete
  Lambda: github-sync  (Python / arm64)  ◀── EventBridge Scheduler (日次 cron)
       │  GitHub REST (常に PAT / urllib3)
       ▼
   github.com
```

注: レスポンス content-type として `text/event-stream` はあり得るが、旧 SSE transport 前提ではなく MCP Streamable HTTP として扱う。
検索が見る `② S3 Vectors`（ベクトル）と、取り込み入力 兼 全文取得元の `① 普通の S3`（md 生テキスト）は別物。

リージョンは `ap-northeast-1`（東京）単一。AgentCore Gateway・S3 Vectors とも東京 GA 済み。

---

## フェーズ一覧（増分が一目でわかる表）

| Phase | 追加される AWS リソース | 同期の入口 | この時点でできること |
|------|------------------------|-----------|---------------------|
| 0 | S3 Vectors / ① S3ミラー / Bedrock KB / S3 data source / **server Lambda** / **AgentCore Gateway(IAM)** | なし | 箱は全部建つ。中身（doc）は空 |
| 1 | （新規リソースなし） | **ローカル CLI** | GitHub の .md を S3 → KB に取り込める |
| 2 | （新規リソースなし。Lambda にロジック実装） | ローカル CLI | **Claude Code から検索できる** |
| 3 | **github-sync Lambda** / **EventBridge Scheduler** | Lambda（手動 + 日次） | 同期が自動化され set-and-forget |

ポイント: **Phase 0 で Gateway まで建ててしまう**ので、Gateway には早い段階で触れる。
sync の Lambda 化（github-sync）と cron だけを最後（Phase 3）に回す。

---

## Phase 0 — CDK 土台

**目的**: 検索の「器」を一括で建てる。doc はまだ入れない。

**建てる AWS リソース**
- **S3 Vectors**（型つき L1 `aws-cdk-lib/aws-s3vectors` の `CfnVectorBucket`/`CfnIndex`）: 1024次元・float32・cosine
- **① S3 ミラーバケット**（L2 `s3.Bucket`）: github-sync が md を置く取り込み元
- **Bedrock Knowledge Base**: `storageConfiguration.type = "S3_VECTORS"`
- **S3 データソース**: `dataSourceConfiguration.type = "S3"`（① のバケットを指す）
- **Lambda `mcp-rag-server`**: 箱だけデプロイ（中身は Phase 2 で実装）
- **AgentCore Gateway**: CDK L2 `Gateway` / `GatewayTarget` + Lambda target（**inbound = AWS IAM(SigV4)** / MCP）
- 各 IAM ロール（KB / Lambda / Gateway、最小権限）。呼び出し側 IAM に `bedrock-agentcore:InvokeGateway`

**手動が必要な作業（IaC 不可）**
- Bedrock コンソールで `amazon.titan-embed-text-v2:0` の **Model access を有効化**（アカウント単位）
- GitHub PAT（`Contents: Read`）を **Secrets Manager に登録**

```
CDK deploy で建つもの（まだ doc は空）

   (あなたのAWSログイン/IAM) ──SigV4──┐
                                      ▼
   [AgentCore Gateway(IAM)] ──> [mcp-rag-server Lambda(空)]
                                      │ (Retrieve + ①GetObject 権限)
                                      ▼
                          [Bedrock KB] ── [② S3 Vectors index(空)]
                                ▲
                          [S3 data source] ── [① S3ミラー(空)]   ← ここに後で流し込む
```

**完了の確認**
- `npx cdk deploy` がエラーなく完了
- `cdk-outputs.json`（`--outputs-file`）に `gatewayUrl` / `gatewayArn` / `knowledgeBaseId` / `mirrorBucketName` が出る（Cognito 関連の出力やシークレットは無い）
- ⚠️ deploy 前に必ず `cdk diff` / `cdk synth` で生成 CloudFormation を確認する
  （AgentCore は CDK L2、S3 Vectors は型つき L1。プロパティ名は CDK / CFN ドキュメントを正とする）

---

## Phase 1 — ローカル CLI で初回取り込み

**目的**: GitHub の Markdown を S3 ミラー → KB に流し込む。**この段階は Lambda を使わず、自分の PC から実行**する。

**新規 AWS リソース**: なし（Phase 0 の S3ミラー / KB / data source をそのまま使う）

**やること**
- `python/functions/github_sync`（共有は `python/src/mcp_rag/*`）を **ローカル CLI** として実装
- GitHub tree API（`recursive=1`）で対象 repo の `.md` / `.mdx` と blob sha を収集（常に PAT / urllib3）
- ① S3 ミラーに本文と `<path>.metadata.json`（`repo`/`path`/`branch`/`sha`/`url`）を PutObject
  - `manifest.json`（`<owner>/<name>/<path>` → blob sha）を1個置いて差分判定。変更/新規だけ Put、消えたら Delete
- 最後に `StartIngestionJob` を呼び、KB が ① の差分だけ埋め込み
- 自分の AWS 認証情報（`aws sso login`）で laptop から叩く

```
[あなたの PC]
   uv run python -m mcp_rag.github_sync   (ローカル実行)
        │  GitHub tree + 本文取得 (PAT / urllib3)
        ▼
   github.com (.md 収集)
        │  変更分だけ PutObject（md + <path>.metadata.json）+ manifest 更新
        ▼
   ① S3 ミラー ──StartIngestionJob──> [Bedrock KB] ──(Titan)──> ② S3 Vectors
```

**完了の確認**
- CLI が `{put:N, deleted:M, skipped:K, ingestionJobId:...}` を返す
- IngestionJob 完了後、② S3 Vectors index にベクトルが入る（件数が 0 でない）

---

## Phase 2 — 検索 Lambda + Gateway 疎通（ここで MCP が動く）

**目的**: Claude Code から MCP 経由で検索できる状態にする。**ここが「動いた！」の瞬間**。

**新規 AWS リソース**: なし（Phase 0 の Lambda にロジックを実装してデプロイ）

**やること**
- `python/functions/mcp_rag_server` に 2 ツールを実装
  - `search_docs`: `Retrieve` + `repo` equals フィルタ → `(repo,path)` 重複排除 → ① から全文 GET（Parent Document Retrieval）
  - `list_repos`: インデックス済み repo 一覧
  - 呼ばれたツール名は `context.client_context.custom["bedrockAgentCoreToolName"]`（`<target>___<tool>` 形式）。
    **`partition("___")` で取り出し、名前なし/不正名は落とさず構造化エラーを返す**（pytest 2ケース必須）
  - `RetrieveAndGenerate` は使わない（クライアント側 LLM と二重生成になる）。`Retrieve` のみ
- Claude Code に登録: `.mcp.json` に `mcp-proxy-for-aws` を噛ませて Gateway を指す（`aws sso login` の資格で SigV4 署名。Bearer ヘッダ固定はしない）

```
[Claude Code]
   │  tools/list, tools/call (JSON-RPC)
   │  mcp-proxy-for-aws が SigV4 署名
   ▼
[AgentCore Gateway(IAM)] ──> [mcp-rag-server Lambda]
                              │  Retrieve(query, filter: repo==owner/name)
                              │  → 重複排除 → ① S3 から md 全文 GET
                              ▼
                  results[] (repo / path / url / score / text=全文)
```

**完了の確認**
- Claude Code の `/mcp` に `rag___search_docs` / `rag___list_repos` が見える
- `search_docs` を `repo` 指定 あり / なし で叩いて結果差分が出る
- 各結果が**ファイル全文**で返り、GitHub permalink が付く

**デバッグの保険**: 検索結果が変なときは、ローカルから `Retrieve` を直叩きして
「RAG が悪い / Gateway 設定が悪い」を 10 分で切り分けられる（ステージ化はしない、保険）。

---

## Phase 3 — sync の Lambda 化 + 日次自動同期

**目的**: Phase 1 のローカル CLI を Lambda に昇格し、毎日勝手に同期されるようにする。

**新規 AWS リソース**
- **Lambda `github-sync`**: Phase 1 の `src/mcp_rag/*` をそのまま再利用して Lambda 化
- **EventBridge Scheduler**: `cron(0 18 * * ? *)` = 03:00 JST
  - context `enableSchedule`（既定 true）で ENABLED / DISABLED を切替。完全手動運用も可

```
EventBridge Scheduler (日次 03:00 JST)
        │  または手動 invoke ({"full":true/false})
        ▼
[github-sync Lambda]
        │  GitHub REST (常に PAT / urllib3)
        │  変更分だけ ① S3 へ Put/Delete + manifest 更新
        │  StartIngestionJob
        ▼
   ① S3 ミラー ──> [Bedrock KB] ── [② S3 Vectors]
```

**完了の確認**
- 手動 `aws lambda invoke ... github-sync` で `{put, deleted, skipped, ingestionJobId}` が返る
- 翌朝の cron 後、CloudWatch Logs で件数を確認
- repo を `cdk/config.ts` に足したら、`npx cdk deploy` 後にフル同期を 1 回手動で叩けば即反映

---

## private Repo / GitHub App（後日・差分のみ）

本仕様は**最初から常に PAT** なので、PAT の見える範囲に private Repo が含まれていれば**追加実装なしで取り込める**。`cdk/config.ts` の `repos` に足して再同期するだけで、検索ロジック・KB・Gateway は変更不要。

守りどころは **MCP の入場資格**（`bedrock-agentcore:InvokeGateway` を持つ IAM）と **GitHub PAT**（Secrets Manager）を社外に出さないこと。

**GitHub App（PAT が使えないセキュリティ要件が出た場合の将来オプション）**: 組織所有・短命トークン・リポジトリ単位権限で PAT より安全。変わるのは `github/client.py` の認証ヘッダ生成だけ（秘密鍵を Secrets Manager に入れ、JWT→installation token を取得）。tree 取得・本文取得・S3 ミラー・KB 同期は変わらないので、認証を差し替え可能な箱に閉じ込めておく。

---

## コスト感（参考）

学習用途（月数十クエリ・500 ファイル想定）で **概ね $0.2〜1.0/月**。
支配項は Titan 埋め込み（入力トークン量）と Lambda 実行時間。**S3 データソースの自動増分で、変わっていない日は再埋め込みが走らず埋め込みコストはほぼゼロ**。① S3 ミラーは月1円未満、② S3 Vectors のアイドル固定費もほぼゼロ。
（OpenSearch Serverless を選ぶと最低 ~$350/月の固定費が乗るので学習用途では選ばない。）
不要時は `npx cdk destroy` で一掃可能。
