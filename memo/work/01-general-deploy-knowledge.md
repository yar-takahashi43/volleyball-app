# デプロイ一般常識（プロジェクト非依存）

MERN などを無料枠で公開するときの共通知識。  
**このファイルにパスワード・本番 URI 全文・JWT などは書かない。**

工程チェックリスト本体: `mern_free_deployment_roadmap.md`

---

## 役割の分離

| レイヤ | 誰が触るか | 典型サービス |
|--------|------------|--------------|
| ブラウザ（ユーザー） | 利用する人 | — |
| Frontend | 開発者 | Vercel / Render Static / Netlify |
| Backend API | 開発者 | Render / Railway / Fly |
| Database | 開発者（インフラ担当） | MongoDB Atlas |

利用する友達に、DB 管理画面や接続文字列を渡す必要は通常ない。

通信の基本形:

```text
ユーザーのブラウザ
  → Frontend（HTTPS）
  → Backend API（HTTPS）
  → MongoDB Atlas
```

---

## MongoDB Atlas の用語

| 用語 | 意味 |
|------|------|
| Organization / Project | Atlas 上の箱。人がログインして管理する単位 |
| Cluster | 実際の MongoDB サーバ群（例: Cluster0） |
| Database | クラスタ内の DB 名（URI のパス部分） |
| Collection | テーブルに相当 |
| Atlas ログインユーザー | ダッシュボード用（メアド）。アプリ接続には使わない |
| Database User | アプリが URI で認証するユーザー（SCRAM 等） |
| IP Access List | どの IP からクラスタへ TCP 接続してよいか |

メニューのよくある場所（UI 名は変わりうる）:

- **Security → Database & Network Access** … Database Users / IP Access List
- **Security → Project Identity & Access** … 人・Teams・Service Account（管理画面用。URI 用ではない）

---

## IP Access List の考え方

- リストに載るのは **Atlas に直接つなぐマシン**（自分の PC、API サーバ）
- エンドユーザーのブラウザ IP は通常不要（ブラウザは Front / API にだけ話す）
- 開発中は回線変更のたびに `/32` が増えやすい。掃除してよいことが多い
- PaaS（Render Free 等）は送信元 IP が変わりやすい → 当面 `0.0.0.0/0` が現実的なことが多い
- `0.0.0.0/0` = パスワードさえ知っていればどこからでも接続試行できる。パスワード強度と URI 秘匿が前提
- Temporary エントリは期限で消える。本番用は常設にする

**Monitoring is Paused** ≠ クラスタ停止。停止時はだいたい Paused + Resume。

---

## 接続文字列（URI）の読み方

```text
mongodb+srv://USER:PASSWORD@HOST/DBNAME?options
```

| 部分 | 役割 |
|------|------|
| USER / PASSWORD | Database User の認証 |
| HOST | クラスタのホスト |
| DBNAME | 使うデータベース名。空だと `test` 等に寄ることがある |
| options | 例: `retryWrites=true&w=majority`（Atlas 推奨の書き込み設定） |

Drivers 画面のコピーをベースにし、プレースホルダを実パスワードに置き、DB 名を明示する。  
パスワードの `@ # %` などは URL エンコードが必要な場合がある。

秘密の保管先: パスワードマネージャ / ローカルメモ帳 / ホストの Environment。**Git に載せない。チャットに実パスワード入り URI を貼らない。**

---

## 環境変数の常識

- Backend の秘密（DB URI、JWT）はサーバ側のみ
- Frontend の `REACT_APP_*` / `VITE_*` はビルド成果物に埋め込まれる → 秘密を入れない
- Front の API の向き先だけを公開変数にする
- Front の env を変えたら再ビルドが必要（CRA / Vite ともビルド時埋め込みが一般的）
- CORS: Backend が許可する Origin は **Frontend の本番 URL と一字一句一致**（`localhost` と `127.0.0.1` は別）

---

## 無料枠でよくあること

- API のスリープ / コールドスタート（初回が遅い）
- プラン・UI・メニュー名の変更
- 「動いているように見えるが IP 未許可で繋がらない」

---

## この案件で学んだ一般パターン（詰まり → 原則）

1. Identity と Database Access を混同しない  
2. 「他の人に使ってほしい」≠「その人の IP を Atlas に追加」  
3. Anywhere ボタンが無くても `0.0.0.0/0` 手入力で同じ  
4. URI に DB 名と options を明示する  
5. チャット消失に備え、一般知識とプロジェクト固有名はファイルに残す
