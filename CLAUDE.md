# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## このリポジトリの状態（最初に読む）

**まだ実装コードが無い、仕様・設計フェーズのプロジェクト。** `python/`（Lambda 本体 = Python 3.13 / boto3）と `cdk/`（インフラ = AWS CDK / TypeScript）ディレクトリはこれから作る。実装の正は次の 2 ファイル:

- **`IMPLEMENTATION_SPEC.md`** — ハンドオフ仕様書。技術スタック（バージョン固定）/ MCP ツール仕様 / IAM / ビルド&デプロイ手順 / アンチゴール。**着手前に §7「重要な注意」を必読。**
- **`docs/architecture-phases.md`** — Phase 0〜3 の段階的構築ガイド（最終構成は不変、作る順番だけ段階化）。

新規ファイルを書くときはこの 2 つのリポジトリ構成（`IMPLEMENTATION_SPEC.md` §5）と命名に合わせる。

## プロジェクトの正体

GitHub 上の複数 repo の Markdown（`.md`/`.mdx`）を**横断セマンティック検索する MCP サーバー**を AWS マネージドサービスで構築する（公開/非公開とも常に PAT で取得）。Claude Code / Codex から MCP 経由で `search_docs` / `list_repos` を呼べる状態がゴール。**学習用途**で、最優先は最小コスト・シンプル・後から private repo に拡張可能であること（可用性 SLA・本番運用は対象外）。CDK / TypeScript を学ぶことも目的なので、IaC は Terraform ではなく AWS CDK v2 (TypeScript) で書く。全リソースは `ap-northeast-1`（東京）単一。

## アーキテクチャ（big picture）

```
Claude Code ─(mcp-proxy-for-aws が SigV4 署名)→ AgentCore Gateway (MCP Streamable HTTP / JSON-RPC)
   → Lambda: mcp-rag-server (Python/arm64)  ─Retrieve(filter: repo)→ Bedrock KB
        └ (repo,path)で重複排除 → ① S3ミラーから md 全文 GET（Parent Document Retrieval）
   EventBridge Scheduler(日次) → Lambda: github-sync (Python/arm64) ─GitHub REST(PAT)→ github.com
        └ 変更分だけ ① 普通のS3 にミラー → StartIngestionJob → KB が差分だけ埋め込み(② S3 Vectors)
```

- ベクトルストアは **② Amazon S3 Vectors**（OpenSearch は使わない＝固定費 ~$350/月を避けるため）。セマンティック検索のみ、BM25 ハイブリッドは非対応。
- KB のデータソースは **S3**。`github-sync` が GitHub の md を **① 普通の S3 バケットにミラー**し（変更分だけ Put、`manifest.json` で blob sha 差分判定、`<path>.metadata.json` で `repo` 等の属性付与）、`StartIngestionJob` で KB が**自動増分**取り込み。① は取り込み入力 兼 検索時の全文取得元。
- 埋め込みは Titan Text Embeddings V2（1024次元）。Gateway の inbound 認証は **AWS IAM(SigV4)**（Cognito は使わない。`aws sso login` ＋ `mcp-proxy-for-aws`、呼び出し側 IAM に `bedrock-agentcore:InvokeGateway`）。

## 段階的構築（docs/architecture-phases.md）

Phase 0 = CDK で器を全部建てる（Gateway まで。doc は空）→ Phase 1 = `github-sync` を**ローカル CLI**として実装し初回 ingest → Phase 2 = `mcp-rag-server` Lambda に検索を実装、Claude Code から疎通（ここで「動いた」）→ Phase 3 = sync を Lambda 化 + EventBridge 日次 cron。**Gateway を早く触る**ため Phase 0 で建て切り、sync の Lambda 化と cron だけ最後に回すのが方針。

## 外すと動かない契約（IMPLEMENTATION_SPEC.md §4 / §7）

- **Gateway→Lambda 呼び出し**: `event` は inputSchema の properties が**平坦展開**された JSON。呼ばれたツール名は `context.client_context.custom["bedrockAgentCoreToolName"]` に `<target>___<tool>`（アンダースコア3つ）形式で入る → **`partition("___")` で取り出し、名前なし/不正名は落とさず構造化エラーを返す（pytest 2ケース必須。`split[1]` は IndexError で落ちるので使わない）**。戻り値は valid JSON（dict）を返せば Gateway が MCP レスポンスに自動ラップする。
- **MCP transport**: クライアント → Gateway は Streamable HTTP。レスポンス content-type として `text/event-stream` はあり得るが、旧 SSE transport 前提では書かない。
- **検索は `Retrieve` のみ + Parent Document Retrieval**。`RetrieveAndGenerate` は使わない。`repo` 絞り込みは `vectorSearchConfiguration.filter` の `equals`（key=`repo`）。Retrieve のチャンクを `(repo,path)` で重複排除し、上位ファイルの**全文を ① S3 から GetObject して返す**（`top_k` は返すファイル数）。巨大ファイルはヒット見出し節だけ＋`truncated:true`。
- **取り込み（S3 データソース）**: github-sync が md を ① 普通の S3 にミラー。`manifest.json`（`<owner>/<name>/<path>`→blob sha）で差分判定し変更分だけ Put、`<path>.metadata.json` で `repo`/`path`/`branch`/`sha`/`url` を付与、最後に `StartIngestionJob`。IN_LINE 直接投入はしない。1データソース同時 1 ジョブ。
- **CDK 部品選定**: L2 があれば L2、無ければ型つき L1（`Cfn*`）、それも無ければ生 `CfnResource`。AgentCore Gateway は `aws-cdk-lib/aws-bedrockagentcore` の `Gateway`/`GatewayTarget`（stable/alpha を着手前に確認）、S3 Vectors は型つき L1 `aws-cdk-lib/aws-s3vectors` の `CfnVectorBucket`/`CfnIndex`。deploy 前に必ず `cdk synth`/`cdk diff` で確認。
- **手動作業**: Bedrock の `amazon.titan-embed-text-v2:0` Model access 有効化（IaC 不可・アカウント単位）。GitHub PAT を Secrets Manager に登録。入場は IAM(SigV4) なのでトークン期限管理は無い。

## ビルド & デプロイ（実装後の想定コマンド・IMPLEMENTATION_SPEC.md §8）

```bash
cd python && uv sync && uv run pytest   # 単体テスト（追加依存ゼロなので bundling/Docker は不要）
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

- 技術スタックはバージョン固定: Python 3.13（`PYTHON_3_13`/arm64, boto3 + urllib3, `uv` 管理）、AWS CDK v2（TypeScript / Node.js 22 LTS / TypeScript 5.x）。`pyproject.toml`/`uv.lock` と `package-lock.json` を commit する。
- GitHub は常に PAT（Secrets Manager）。private repo は `cdk/config.ts` の `repos` に足すだけで追加実装なしに取り込める。**KB / Gateway / 検索ロジックは変更不要。** 認証は差し替え可能に作り、GitHub App は将来オプション。
- Lambda code は CDK asset として運ぶ。urllib3 のみで追加依存ゼロなので、**素の `lambda.Function` + `Code.fromAsset("../python")`（Docker bundling 不要）**。`PythonFunction` や別 artifact bucket・手動 zip upload は使わない。
- ローカルデバッグは pytest（boto3 は botocore Stubber で差し替え）/ local event 実行 / SAM local invoke まで。AgentCore Gateway、S3→KB 同期、S3 Vectors の結合確認は dev stack に deploy して見る。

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
