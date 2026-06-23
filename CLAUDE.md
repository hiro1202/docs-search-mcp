# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## このリポジトリの状態（最初に読む）

**まだ実装コードが無い、仕様・設計フェーズのプロジェクト。** `go/`（Lambda 本体）と `cdk/`（インフラ = AWS CDK / TypeScript）ディレクトリはこれから作る。実装の正は次の 2 ファイル:

- **`IMPLEMENTATION_SPEC.md`** — ハンドオフ仕様書。技術スタック（バージョン固定）/ MCP ツール仕様 / IAM / ビルド&デプロイ手順 / アンチゴール。**着手前に §7「重要な注意」を必読。**
- **`docs/architecture-phases.md`** — Phase 0〜3 の段階的構築ガイド（最終構成は不変、作る順番だけ段階化）。

新規ファイルを書くときはこの 2 つのリポジトリ構成（`IMPLEMENTATION_SPEC.md` §5）と命名に合わせる。

## プロジェクトの正体

GitHub 上の複数 public repo の Markdown（`.md`/`.mdx`）を**横断セマンティック検索する MCP サーバー**を AWS マネージドサービスで構築する。Claude Code / Codex から MCP 経由で `search_docs` / `list_repos` を呼べる状態がゴール。**学習用途**で、最優先は最小コスト・シンプル・後から private repo に拡張可能であること（可用性 SLA・本番運用は対象外）。CDK / TypeScript を学ぶことも目的なので、IaC は Terraform ではなく AWS CDK v2 (TypeScript) で書く。全リソースは `ap-northeast-1`（東京）単一。

## アーキテクチャ（big picture）

```
Claude Code ─JWT(Cognito M2M)→ AgentCore Gateway (MCP Streamable HTTP / JSON-RPC)
   → Lambda: mcp-rag-server (Go/arm64)  ─Retrieve(filter: repo)→ Bedrock KB
                                                                  ↑ (IN_LINE ingest)
   EventBridge Scheduler(日次) → Lambda: github-sync (Go/arm64) ─GitHub REST→ github.com
                                          ↓ Bedrock KB は S3 Vectors(1024次元/cosine) を vector store に持つ
```

- ベクトルストアは **Amazon S3 Vectors**（OpenSearch は使わない＝固定費 ~$350/月を避けるため）。セマンティック検索のみ、BM25 ハイブリッドは非対応。
- KB のデータソースは **CUSTOM**（GitHub ネイティブコネクタは存在しない）。`github-sync` が `IngestKnowledgeBaseDocuments` で Markdown 本文を直接投入する（S3 経由しない）。
- 埋め込みは Titan Text Embeddings V2（1024次元）。Gateway の inbound 認証は Cognito の CUSTOM_JWT（M2M client credentials）。

## 段階的構築（docs/architecture-phases.md）

Phase 0 = CDK で器を全部建てる（Gateway まで。doc は空）→ Phase 1 = `github-sync` を**ローカル CLI**として実装し初回 ingest → Phase 2 = `mcp-rag-server` Lambda に検索を実装、Claude Code から疎通（ここで「動いた」）→ Phase 3 = sync を Lambda 化 + EventBridge 日次 cron。**Gateway を早く触る**ため Phase 0 で建て切り、sync の Lambda 化と cron だけ最後に回すのが方針。

## 外すと動かない契約（IMPLEMENTATION_SPEC.md §4 / §7）

- **Gateway→Lambda 呼び出し**: `event` は inputSchema の properties が**平坦展開**された JSON。呼ばれたツール名は `context.ClientContext.Custom["bedrockAgentCoreToolName"]` に `<target>___<tool>`（アンダースコア3つ）形式で入る → `strings.SplitN(..., "___", 2)[1]` で取る。戻り値は valid JSON を返せば Gateway が MCP レスポンスに自動ラップする。
- **MCP transport**: クライアント → Gateway は Streamable HTTP。レスポンス content-type として `text/event-stream` はあり得るが、旧 SSE transport 前提では書かない。
- **検索は `Retrieve` のみ**。`RetrieveAndGenerate` は使わない（クライアント側 LLM と二重生成になる）。`repo` 絞り込みは `vectorSearchConfiguration.filter` の `equals`（key=`repo`）。
- **ingest**: `sourceType=IN_LINE`、`customDocumentIdentifier.id="<repo>#<path>"` で冪等。metadata は `repo`/`path`/`branch`/`sha`/`url`（全 STRING）。Ingest+Delete はアカウント合計 **10 並列**・25件/call の上限あり。
- **CDK は L2 優先、足りない部分だけ L1。** AgentCore Gateway は `aws-cdk-lib/aws-bedrockagentcore` の `Gateway` / `GatewayTarget` / `LambdaTargetConfiguration` を使う。S3 Vectors は CloudFormation L1 `CfnResource`（`AWS::S3Vectors::*`）。deploy 前に必ず `cdk synth` / `cdk diff` で生成 CloudFormation を確認する。
- **手動作業**: Bedrock の `amazon.titan-embed-text-v2:0` Model access 有効化（IaC 不可・アカウント単位）。Cognito M2M トークンは 60 分失効。public でも GitHub anonymous は 60 req/hour なのでファイル数次第で PAT 推奨。

## ビルド & デプロイ（実装後の想定コマンド・IMPLEMENTATION_SPEC.md §8）

```bash
cd go && make test build       # arm64 / handler=bootstrap を dist/{mcp-rag-server,github-sync}/ に生成
cd ../cdk
npm ci
npm run build
npx cdk bootstrap              # 初回のみ
npx cdk synth
npx cdk diff                   # 生成 CloudFormation 確認は必須
npx cdk deploy --outputs-file cdk-outputs.json
# 初回フル同期（Lambda 化後）
aws lambda invoke --function-name mcp-rag-sync --payload '{"full":true}' \
  --cli-binary-format raw-in-base64-out /tmp/out.json --region ap-northeast-1
```

- 技術スタックはバージョン固定: Go 1.26（`provided.al2023`/arm64）、AWS CDK v2（TypeScript / Node.js 22 LTS / TypeScript 5.x）。`npm install` 後は `package-lock.json` を commit する。
- private repo 拡張は GitHub クライアントの認証ヘッダだけの差分（`githubAuthMode: "pat"` + Secrets Manager）。**KB / Gateway / 検索ロジックは変更不要。**
- Lambda code は CDK asset として運ぶ。`go/dist/<function>/bootstrap` を `lambda.Code.fromAsset(...)` で参照し、CDK bootstrap bucket にアップロードさせる。Terraform 風の別 artifact bucket や手動 zip upload は作らない。
- ローカルデバッグは Go unit test / local event 実行 / SAM local invoke まで。AgentCore Gateway、Bedrock KB、S3 Vectors の結合確認は dev stack に deploy して見る。

## MCP サーバー（.mcp.json）

AWS ドキュメント参照用に `aws-knowledge`（リモート HTTP）と `aws-mcp`（uvx プロキシ）が設定済み。新サービスの CDK / CloudFormation / API 仕様を確認するときに使う。

## Skill routing

When the user's request matches an available skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Product ideas/brainstorming → invoke /office-hours
- Strategy/scope → invoke /plan-ceo-review
- Architecture → invoke /plan-eng-review
- Design system/plan review → invoke /design-consultation or /plan-design-review
- Full review pipeline → invoke /autoplan
- Bugs/errors → invoke /investigate
- QA/testing site behavior → invoke /qa or /qa-only
- Code review/diff check → invoke /review
- Visual polish → invoke /design-review
- Ship/deploy/PR → invoke /ship or /land-and-deploy
- Save progress → invoke /context-save
- Resume context → invoke /context-restore
