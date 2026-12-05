# konoka2018

マイクラ統合版アドオン「クリーパー乗り物セット」のダウンロードサイトです。
フォルダ名＝サイト名＝リポジトリ名＝ **konoka2018** で統一しています。

## サイトの内容

- `index.html` — ダウンロードページ本体（静的サイト。Vercel にそのまま置けます）
- `creeper_vehicles.mcaddon` — アドオン本体 v1.2（サイト直置きの予備ダウンロード用）
- `img/` — 紹介画像5点
  - `car.webp` クリーパー号（車）
  - `plane.webp` クリーパー飛行機
  - `airship.webp` クリーパー飛行船
  - `balloon.webp` クリーパー気球
  - `robot.webp` クリーパーロボット

収録アイテム（全5種）：乗って運転できる車、乗って飛べる飛行機・飛行船・気球、火薬でテイムすると自動でついてくるロボット。

## アドオンの導入方法（遊ぶ人向け）

1. ダウンロードした `creeper_vehicles.mcaddon` を開く → マイクラが起動してインポートされる
2. ワールド設定で「リソースパック」と「ビヘイビアパック」の両方を有効化する
3. クリエイティブのスポーンエッグ（検索「クリーパー」）から5種を呼び出す

※ Switch はファイルを直接開けないため、スマホ／PCで取り込んだワールド経由で遊びます。

## ダウンロード数の仕組み

- メインのダウンロードボタンは、GitHub リポジトリ **getegeteakete/konoka2018** の
  Release（タグ **v1.2**）のアセット `creeper_vehicles.mcaddon` へのリンクになっています。
- GitHub は Release アセットのダウンロード数を自動で数えており、ページの JavaScript が
  GitHub API（`https://api.github.com/repos/getegeteakete/konoka2018/releases/tags/v1.2`）
  から全アセットの `download_count` を取得・合計して「ダウンロード数：○○回」と表示します。
- API が取得できないときは「―」表示になり、ページ自体は壊れません。
- サイト直置きの `.mcaddon` への予備リンクもありますが、**予備リンク経由のダウンロードは
  GitHub のカウントに入りません**。数を正確に数えたい場合は Release リンクを使ってください。
- 新バージョンを出すときは、Release のタグと `index.html` 内の `RELEASE_TAG` 定数と
  ボタンのリンク先を、新しいタグに合わせて書き換えてください。

## 追跡タグの仕組みと差し替え方法

### Vercel Analytics
- `index.html` に `/_vercel/insights/script.js` を組み込み済みです。
  Vercel にデプロイするだけで自動的に有効になり、アクセス数が計測されます。
- ダウンロードボタンのクリックは `download` というカスタムイベントでも送信されます
  （Vercel ダッシュボードの Analytics → Events で確認できます）。

### Google Analytics（任意）
- `index.html` の `<head>` 内、コメントで囲まれた箇所にある
  `GA_MEASUREMENT_ID = 'G-XXXXXXXXXX'` を、自分の Google Analytics 測定ID
  （例：`G-ABC1234567`）に差し替えると有効になります。
- 差し替えない間はタグ自体が読み込まれず、何も送信されません。
- ダウンロードクリックは GA にも `download` イベントとして送られます。

### UTMパラメータ
- ページURLに付いた `utm_source` / `utm_medium` / `utm_campaign` / `utm_term` / `utm_content` は
  自動で保持され（同一セッション内は引き継がれます）、ダウンロードリンクと
  解析イベントにも引き継がれます。「どこから来たダウンロードか」が分かるようになります。

## デプロイ手順メモ

### GitHub
1. リポジトリ `getegeteakete/konoka2018`（Public）を作成する
2. このフォルダの中身一式（`index.html` / `README.md` / `creeper_vehicles.mcaddon` / `img/`）を push する
3. Releases でタグ `v1.2` の Release を作り、アセットに `creeper_vehicles.mcaddon` を添付する
   （これをやらないとダウンロード数表示が「―」になります）

### Vercel
1. Vercel でプロジェクト `konoka2018` を作成し、上記 GitHub リポジトリを接続する
   （または、このフォルダをそのまま静的サイトとしてデプロイする）
2. Framework Preset は「Other」、ビルド設定は不要（静的ファイルのみ）
3. デプロイ後、プロジェクトの Analytics を有効化すると Vercel Analytics が動き始めます
4. 公開URLでページが開けること、ダウンロードボタンとダウンロード数表示を確認する

## 注意

- 本アドオンは非公式のファンメイド作品です。Minecraft 公式製品ではありません。
- 販売する場合は、Minecraft の EULA／商用利用条件を別途確認してください。
  公式マーケットプレイスでの販売にはパートナー登録が必要です。
