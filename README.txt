# LUX HOME — Webアプリ公開用ファイル

## 含まれるもの
- `index.html`：LUX HOME v16
- `manifest.webmanifest`：ホーム画面追加用の設定
- `sw.js`：オフライン表示用キャッシュ
- `icon-192.png` / `icon-512.png`：アプリアイコン

## GitHub Pagesで公開する手順
1. GitHubにサインインし、新しいRepositoryを作成（例：`lux-home`）。
2. このフォルダ内の5ファイルをRepositoryの一番上にアップロードしてCommit。
3. Repositoryの Settings → Pages を開く。
4. Build and deployment を「Deploy from a branch」にし、Branchを `main`、Folderを `/(root)` にしてSave。
5. 発行された `https://<ユーザー名>.github.io/lux-home/` をiPhoneのSafariで開く。
6. Safariの共有ボタン →「ホーム画面に追加」。

## 現時点の制約
この版はPWAとして公開できる土台です。iCloudカレンダーの自動同期はまだ入っていません。
カレンダー連携には認証・権限許可・安全なトークン保管を行う別の連携処理が必要です。公開URLを作っただけでiCloudの予定が読み取れることはありません。

## 公開前の安全メモ
- GitHub Pagesの公開URLと公開リポジトリ内のファイルは、URLを知っている人など第三者から閲覧できる前提です。noindexは検索結果への掲載を抑える指示で、アクセス制限ではありません。
- 予定・メモ・チェックリストなどの入力内容は、このアプリを開いたブラウザのlocalStorageに保存します。GitHubリポジトリへ自動送信する処理や、ログイン・APIキーは含めていません。
- 共有端末では入力内容を見られる可能性があります。端末ロックを使い、他人と共有するブラウザではプライベートな予定や情報を入力しないでください。
- 公開後も、個人情報・住所・連絡先・パスワード・認証コード・秘密の予定は、HTMLや公開リポジトリに書き込まないでください。
