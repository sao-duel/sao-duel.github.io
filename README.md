# SAOのデュエル（非公式ファン試作）公開パッケージ

初撃・半減・全損で戦うリアルタイム間合いデュエルの、GitHub Pages 用公開パッケージです（ゲーム本体 ver.5）。

## 注意書き

- 本作は**非公式のファン作品**であり、**非商用**です。原作・公式とは一切関係ありません。
- 公式の画像・音楽・音声・キャラクターの似せ絵などの公式素材は使用していません。画面・アイコン・OGP画像はすべてオリジナル図案です。
- 解放状態などの保存データは、訪問者ごとのブラウザ（localStorage）に保存されます。サーバーには何も送信されません。
- アクセス解析（GoatCounter 等）は**未導入**です。導入する場合はサイトコードを作成してから `index.html` にタグを追加してください。

## ファイル一覧

| ファイル | 内容 |
| --- | --- |
| `index.html` | ゲーム本体＋PWA/OGPメタ＋Service Worker登録＋更新バナー |
| `sw.js` | Service Worker（`CACHE_NAME = "sao-duel-pwa-v1"`） |
| `manifest.webmanifest` | PWAマニフェスト |
| `icon-192.png` / `icon-512.png` / `icon-maskable-512.png` | PWAアイコン（オリジナル図案） |
| `apple-touch-icon.png` | iOS用アイコン（180×180） |
| `ogp.png` | SNS共有用画像（1200×630） |
| `share.html` | SNS共有用軽量ページ（OGPタグ＋即 `./` へ遷移） |

## GitHub Pages への上げ方

1. GitHub で新しい**公開（Public）リポジトリ**を作成する（例: `sao-duel`）。
2. このフォルダの**全ファイル**をリポジトリのルートにアップロードする（`index.html` がルート直下に来ること）。
3. リポジトリの **Settings → Pages** で、Source を「Deploy from a branch」、Branch を `main` / `/ (root)` にして保存する。
4. 数分後、`https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される。
5. 公開URLが確定したら、`share.html` と `index.html` の `og:image` / `twitter:image` を**絶対URL**（例: `https://<ユーザー名>.github.io/<リポジトリ名>/ogp.png`）に差し替え、`og:url` も追加する（相対パスのままだと一部のSNSで画像が表示されません）。

SNSで共有するときは `share.html` のURLを貼ると、OGP画像付きで表示されてゲーム本体へ遷移します。

## 更新時の手順

1. ゲーム本体を更新したら、新しい `index.html` を作り直す（PWA/OGP/SW登録/更新バナーの追加ブロックはコメント `PUBLIC PACKAGE ADDITION` で明示してあるので、そのまま引き継ぐ）。
2. `sw.js` の `CACHE_NAME` の末尾番号を1つ上げる（例: `sao-duel-pwa-v1` → `sao-duel-pwa-v2`）。
3. `index.html` と `sw.js` をリポジトリに上げ直す（アイコン等を変更した場合はそのファイルも）。
4. 開きっぱなしの訪問者には「新しいバージョンがあります。タップして更新」バナーが出る。自動再読み込みはしない。

## 動作メモ

- Service Worker は **https の公開ホストでのみ**登録されます。`file://` で開いた場合や localhost 検証では登録されず、通常のWebページとして遊べます。
- オフライン時はキャッシュ済みの `index.html` が表示されます。
