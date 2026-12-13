# 鍛錬 / Kintore — Training Log

iPhone のホーム画面から起動できる、シンプルなフリーウェイト・トレーニング記録アプリ。
バックエンド不要、依存パッケージなし、`index.html` 1ファイルで完結します。

![tab](https://img.shields.io/badge/tabs-記録%20|%20履歴%20|%20推移%20|%20連携-d4ff00?style=flat-square&labelColor=0a0a0a)
![storage](https://img.shields.io/badge/storage-localStorage-888?style=flat-square&labelColor=0a0a0a)
![license](https://img.shields.io/badge/license-MIT-888?style=flat-square&labelColor=0a0a0a)

---

## 機能

- **記録** — 部位別ピッカー（胸 / 背 / 肩 / 腕 / 脚 / 体幹 / カスタム）から種目を選択し、セット × 重量 × レップを入力
- **履歴** — セッション別に展開可能。総ボリューム・部位コード表示
- **推移** — 種目別の折れ線グラフ。最大重量 / 総ボリューム / 推定1RM (Epley式) を切替
- **連携**
  - Notion 用 Markdown をクリップボードにコピー
  - Google カレンダー用 `.ics` をダウンロード
  - 全データを JSON でバックアップ / 復元

---

## iPhone へのインストール (PWA 化)

1. このリポジトリで GitHub Pages を有効化（下記参照）
2. 発行された URL を iPhone の **Safari** で開く
3. 共有ボタン → **「ホーム画面に追加」**
4. ホーム画面のアイコンをタップするとフルスクリーンで起動

データは Safari の `localStorage` に保存されます。Safari のサイトデータを消すと記録も消えるため、定期的に「連携」タブから JSON バックアップを取ってください。

### クラウド同期（GitHub Gist）

「連携」タブの **クラウド同期** に GitHub のトークンを登録すると、記録を保存・削除するたびに、あなたの GitHub の**非公開 Gist** へ自動でコピーします。

1. 「連携」タブ → クラウド同期 → **GitHub のトークン作成ページ** を開く（`gist` 権限にチェック済み）
2. 有効期限を選んで **Generate token** → 表示されたトークンをコピー
3. アプリに貼り付けて **接続**

- ホーム画面のアイコンを削除したり機種変更したりしても、同じトークンで接続すれば既存の Gist を見つけて記録を復元します
- 通信できないときは変更を保留し、オンラインに戻ったときやアプリを開いたときに送信します
- 複数の端末で使っても、記録は ID 単位で統合されます（削除した記録は復活しません）
- Gist は変更履歴（リビジョン）を残すため、過去の状態も確認できます
- トークンは端末内の `localStorage` に保存されます。`gist` 権限だけを付け、有効期限を設定してください。トークンが期限切れになると画面上部に警告が出ます

### データ保護の仕組み

- **自動スナップショット** — 記録の追加・削除・インポート・復元の直前の状態を端末内に最大10件保存。「連携」タブから元に戻せます
- **壊れたデータで上書きしない** — 保存データが読めない場合は生データを退避し、スナップショットから自動復旧します
- **入力途中の自動保存** — 記録タブの入力内容は下書きとして保存され、再読み込みやアプリ更新でも消えません
- **複数タブ対策** — 保存時は常に最新の保存内容に対して変更を適用し、古い画面で上書きしません
- **バックアップのリマインド** — 7日以上バックアップしていない（かつクラウド同期が正常でない）と画面上部に表示。iPhone では共有シートから「ファイルに保存」や iCloud Drive に保存できます
- **緊急書き出し** — CDN 障害などでアプリが起動しなくても、データを書き出せる画面を表示します
- データのキーと形式（`workouts:all_v1` / 配列）は互換性のため変更しません

> ⚠️ ホーム画面のアイコンを削除すると、そのアプリのデータも消えます。アイコンを入れ直す前に必ずバックアップしてください。公開 URL（ユーザー名やドメイン）が変わった場合も、データは引き継がれません。

---

## GitHub にアップする手順

### A. ブラウザだけで完結する方法（推奨・最速）

1. GitHub にログインし、右上の **+ → New repository** をクリック
2. Repository name に `kintore`（任意）を入力、**Public** を選択、**Add a README file** にチェック → **Create repository**
3. 作成されたリポジトリのページで **Add file → Upload files**
4. 手元の `index.html` と `README.md` をドラッグ＆ドロップ → **Commit changes**

### B. コマンドラインから

```bash
# 新しいフォルダで初期化
mkdir kintore && cd kintore

# index.html と README.md を配置（このリポジトリの内容をコピー）

git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/kintore.git
git push -u origin main
```

---

## GitHub Pages で公開する

1. リポジトリの **Settings → Pages**
2. **Source** で `Deploy from a branch` を選択
3. **Branch** を `main` / `(root)` に設定 → **Save**
4. 数十秒後にページ上部に `https://<YOUR_USERNAME>.github.io/kintore/` のような URL が表示される
5. その URL を iPhone の Safari で開く

---

## ファイル構成

```
kintore/
├── index.html      ← アプリ本体（React + Recharts を CDN から読み込み）
├── README.md
└── .gitignore
```

ビルドステップなし。`index.html` を直接ブラウザで開けば動きます。

---

## 技術メモ

- **React 18** / **Recharts 2.12** を CDN から読み込み（オフライン非対応）
- **Babel Standalone** でブラウザ内 JSX 変換（ロード時に一瞬の遅延あり）
- データ永続化は `localStorage`（端末ローカル）
- 推定1RMは Epley 式 `weight × (1 + reps / 30)`
- ストリーク日数はトップ右上に表示（連続記録日カウンタ）

---

## カスタマイズしたい場合

`index.html` 内の `EXERCISE_LIBRARY` を編集すると種目リストを変更できます。
配色は `const C = { ... }` でまとめて管理しています。

---

## ライセンス

MIT
