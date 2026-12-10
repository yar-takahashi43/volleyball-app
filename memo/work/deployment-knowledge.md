# デプロイ作業ナレッジ — 入口

チャットが消えても、ここから辿れば再開できる。

## ファイルの分け方

| ファイル | 中身 |
|----------|------|
| [`01-general-deploy-knowledge.md`](01-general-deploy-knowledge.md) | **一般常識**（Atlas の用語、IP の意味、URI の読み方、CORS など。他案件にも使える） |
| [`02-project-settings.md`](02-project-settings.md) | **このプロジェクト専用**（サービス名、Org/Cluster、環境変数名、構成図。秘密の実値は書かない） |
| [`mern_free_deployment_roadmap.md`](mern_free_deployment_roadmap.md) | デプロイ工程のフェーズと完了条件 |
| [`../ai/phase8/task-9-release-deploy-2026-11-22.md`](../ai/phase8/task-9-release-deploy-2026-11-22.md) | 案件 Phase 8 の手順・通し確認 |

### ルールとの関係

| 置き場 | 用途 |
|--------|------|
| `memo/work/` | 知識・構成名・詰まり・進捗・総括（人が見返す成果物） |
| `.cursor/rules/` | エージェントが毎回守る行動 |

必要なら後から rule に「デプロイ支援時は `memo/work/deployment-knowledge.md` を読め」と足せる。

---

## いまの進捗（2026-12-10）

### 案件（アプリ Phase 8）

- リポジトリ側準備: Done
- PR → main: ユーザー実施済み（当時の申告）
- Render 本番・通し確認: 未着手

### デプロイ工程 md

| 工程 | 状態 |
|------|------|
| Phase 2 Atlas | 準備ほぼ完了（Cluster0、DB ユーザー、`0.0.0.0/0`、URI 方針） |
| Phase 3 Backend | 未着手 ← 次 |
| Phase 4 Frontend | 未着手（この案件は Render Static 前提。roadmap の Vercel 候補と要突合） |

### 再開の最初の一手

1. Front デプロイ失敗修正: `render.yaml` の `staticPublishPath` を `./build` に変更済み（要 commit/push → 再デプロイ）  
2. API / Front の本番 URL 確認 → `CLIENT_ORIGIN` / `REACT_APP_API_URL` が実 URL と一致するか  
3. 本番通し確認（登録〜試合〜スコア）  

### 詰まり（2026-12-10）

- Render ログ: `Publish directory ./volleyball-front/build does not exist!`
- 原因: `staticPublishPath` は **rootDir 基準**。`rootDir: volleyball-front` なのに `./volleyball-front/build` だと二重パスになる
- npm audit / ESLint 警告は今回の失敗原因ではない（ビルド自体は成功していた）  


---

## 総括用（後で追記）

ユーザーが「総括して」と言ったら、ここにまとめる。

- 完了した工程と未完了
- 詰まった点（一般側 `01` に原則化済みのものは参照リンク）
- 構成の最終決定（URL を `02` の未記入枠に転記）
- 残作業と次フェーズ（アプリ Phase 9/10 含む）
