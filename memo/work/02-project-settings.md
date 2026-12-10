# volleyball-app プロジェクト専用設定

誰が見ても「何という名前の構成か」が分かる一覧。  
**パスワード・完成した接続文字列全文・JWT の実値は書かない。**  
それらはローカルメモ帳 / Render Dashboard のみ。

一般常識は `01-general-deploy-knowledge.md` を参照。

---

## 1. リポジトリ・コード構成

| 項目 | 値 |
|------|-----|
| GitHub（想定） | `yar-takahashi43/volleyball-app` |
| 構成 | monorepo |
| Frontend ディレクトリ | `volleyball-front`（React / CRA / PWA） |
| Backend ディレクトリ | `volleyball-back`（Express） |
| Blueprint | `render.yaml`（リポジトリルート） |
| 本番に載せるブランチ（方針） | `main` |
| 作業ブランチ例 | `feature/fix_score`（Phase 0〜8 まとめ commit あり） |

ローカル起動の正:

| 役割 | URL（開発の正） |
|------|-----------------|
| Front | `http://localhost:3000` |
| API | `http://localhost:5001` |
| Front の API 向き先 | `REACT_APP_API_URL=http://localhost:5001`（末尾スラッシュなし。`Api.js` が `/api` を付与） |
| CORS | `CLIENT_ORIGIN=http://localhost:3000` |

Backend 起動:

- 開発: `npm run dev`（nodemon）
- 本番相当: `npm start`（`node server.js`）

---

## 2. 本番インフラ（案件で確定した方針）

案件 Phase 8 時点の確定:

```text
ブラウザ
  → Render Static（volleyball-front）
  → Render Web Service（volleyball-api）
  → MongoDB Atlas（Cluster0 / DB volleyball）
```

| 役割 | サービス名（Render） | rootDir / 備考 |
|------|----------------------|----------------|
| API | `volleyball-api` | `volleyball-back` / `npm start` / health `/` |
| Front | `volleyball-front` | `volleyball-front` / build → `build` / SPA rewrite `/*` → `/index.html` |

補足: `mern_free_deployment_roadmap.md` では Front 候補が Vercel になっている。  
**このプロジェクトの実装・Blueprint は Render Static 前提。** 変更するなら両方の文書を揃える。

---

## 3. MongoDB Atlas（このアカウントの名前）

| 項目 | 値 | 秘密？ |
|------|-----|--------|
| Organization | （画面表示例）`黎's Org - 2024-02-05` 系 | いいえ |
| Project | `Project 0` | いいえ |
| Cluster | `Cluster0`（FREE / AWS `ap-northeast-1` Tokyo） | いいえ |
| ホスト名の一部 | `cluster0.oyldqdz.mongodb.net` | 低（パスワード無しなら可） |
| Database User | `yar-takahashi43`（SCRAM / readWriteAnyDatabase） | ユーザー名は可。**パスワードは不可** |
| 本番 DB 名 | `volleyball` | いいえ |
| IP（本番向け） | `0.0.0.0/0` Comment: `Render production` | いいえ |

接続文字列の**形**（メモ帳用。実パスワードは自分だけが知る）:

```text
mongodb+srv://yar-takahashi43:<PASSWORD>@cluster0.oyldqdz.mongodb.net/volleyball?retryWrites=true&w=majority
```

Render ではこの完成形を環境変数 **`MONGOURL`** に入れる。

---

## 4. 環境変数名（値は書かない）

### Backend（`volleyball-api` / ローカル `.env`）

| 変数名 | 用途 | 本番の入れ方 |
|--------|------|--------------|
| `MONGOURL` | Atlas 接続 | Dashboard 手動（`sync: false`） |
| `JWT_SECRET` | JWT 署名 | 同上。長いランダム。本番未設定なら起動失敗 |
| `JWT_EXPIRES_IN` | 有効期限 | Blueprint 既定 `7d` 可 |
| `CLIENT_ORIGIN` | CORS 許可 Origin | **Front の HTTPS URL**（末尾スラッシュなし） |
| `NODE_ENV` | 実行モード | 本番 `production` |
| `PORT` | 待受ポート | ローカル `5001`。Render は自動注入が多い |

### Frontend（ビルド時）

| 変数名 | 用途 | 本番の入れ方 |
|--------|------|--------------|
| `REACT_APP_API_URL` | API のベース URL | **API の HTTPS URL**（末尾スラッシュなし） |

相互リンク:

- `CLIENT_ORIGIN` = Front の URL  
- `REACT_APP_API_URL` = API の URL  
片方を変えたらもう方も更新し、Front は再ビルド（Redeploy）。

---

## 5. 秘密情報の置き場所（このプロジェクト）

| もの | 置き場所 | Git |
|------|----------|-----|
| Atlas DB パスワード / 完成 URI | 個人メモ帳 or パスワードマネージャ | 禁止 |
| Render の env 実値 | Render Dashboard | 禁止 |
| ローカル `.env` | 各パッケージ直下（gitignore） | 禁止 |
| `.env.example` | リポジトリ | 可（ダミーのみ） |

---

## 6. 関連ドキュメント

| ファイル | 内容 |
|----------|------|
| `Readme.md` | 起動・デプロイ概要 |
| `render.yaml` | Render サービス定義 |
| `memo/ai/phase8/task-9-release-deploy-2026-11-22.md` | 案件 Phase 8 手順・通し確認 |
| `memo/work/mern_free_deployment_roadmap.md` | デプロイ工程フェーズ |
| `memo/work/01-general-deploy-knowledge.md` | 一般常識 |
| `memo/work/deployment-knowledge.md` | 進捗・再開・総括の入口 |

---

## 7. 未記入枠（デプロイ後に追記）

| 項目 | 値 |
|------|-----|
| 本番 Front URL | （未定） |
| 本番 API URL | （未定） |
| Render アカウントメール（管理用メモ） | （任意・個人用。共有しないならここは空で可） |
| 通し確認完了日 | （未定） |
