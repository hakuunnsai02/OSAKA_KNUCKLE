# OSAKA KNUCKLE — GitHub Pages & PWA 公開手順

このZIP内のファイルをそのままGitHubにアップロードするだけで、iPhone / Androidの両方で「ホーム画面に追加」できるWebアプリ（PWA）として公開できます。

## 同梱ファイル
- `index.html` — ゲーム本体（PWA対応・Service Worker登録済み）
- `manifest.json` — アプリ名・全画面表示・横向き・アイコン設定
- `sw.js` — オフライン動作のためのキャッシュ処理
- `icon-192.png` / `icon-512.png` — ホーム画面用アプリアイコン
- `README.md` — この手順書

## 手順
1. GitHubで新しいリポジトリ（**Public**）を作成します（例: `osaka-knuckle`）。
2. リポジトリ画面で **uploading an existing file** を開き、解凍した上記ファイルをすべてドラッグ＆ドロップして **Commit changes** します。
3. **Settings → Pages** を開きます。
4. **Build and deployment** の Source を `Deploy from a branch`、Branch を `main` / `/ (root)` に設定して **Save** します。
5. 1〜3分ほど待つと `https://ユーザー名.github.io/リポジトリ名/` が発行されます。
6. スマホでそのURLを開き、
   - **iPhone (Safari)**: 共有ボタン → 「ホーム画面に追加」
   - **Android (Chrome)**: 右上メニュー → 「ホーム画面に追加」／「アプリをインストール」
   でアプリアイコンから全画面起動できるようになります。

## ゲームを更新したいとき
`index.html` を差し替えてCommitし、`sw.js` 先頭の `'osaka-knuckle-v1'` を `'osaka-knuckle-v2'` のように書き換えると、スマホ側にも新しいバージョンが反映されます。
