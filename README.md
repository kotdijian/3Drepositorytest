# 文化遺産の3D公開デモ · 3Drepositorytest

文化財の3DデータをGitHub Pagesで公開するためのデモです。飛騨市の縄文石棒を収録したメッシュ版と、ガウシアンスプラッティング（3DGS）版を選べます。各デモが独自の資料台帳を読み込むので、扱う遺跡・博物館や資料の件数はそれぞれ自由に設定できます。

[公開ポータル](https://kotdijian.github.io/3Drepositorytest/) ・ [メッシュ版](https://kotdijian.github.io/3Drepositorytest/mesh/) ・ [メッシュ版・地図なし](https://kotdijian.github.io/3Drepositorytest/mesh/?map=0) ・ [3DGS版](https://kotdijian.github.io/3Drepositorytest/3dgs/)

**English.** This repository contains two independent cultural heritage demos. The mesh viewer displays textured GLB models with bilingual catalogue records and an optional site map. The 3DGS catalogue records bilingual work titles, creators, materials and descriptions for Gaussian PLY or SOG files. The viewer displays these fields in the selected language. Each demo reads its own UTF-8 catalogue. Upload a model to the corresponding `models/` directory, then add one row to that demo’s catalogue using a relative path such as `models/sample.ply`.

## 公開前に確認すること

**このGitHub Pagesサイトは、少数の資料で閲覧・登録方法を試すデモです。** 継続的に多数の資料を公開する場合は、モデルの配信、アクセス権管理、原本の保存・バックアップを担う基盤を別途設計してください。Gitでは大きなバイナリファイルを差し替えるたびに旧版も履歴に残り、リポジトリ容量やクローン時の転送量が増えます。Pagesにも公開サイト1 GBの上限と月100 GBのソフト帯域制限があります。[GitHub Pagesの利用制限](https://docs.github.com/ja/pages/getting-started-with-github-pages/github-pages-limits)

**公開リポジトリに置いたGLB・PLY・SOGは、そのファイル自体を誰でもダウンロードできます。** ビューワーのダウンロードボタンの有無にかかわらず、リポジトリや配信URLから取得できます。公開可能な解像度の派生データを用意し、権利者・所蔵者との合意や利用条件を確認してください。地図なし表示でも、公開CSVや説明文に含まれる所在地・緯度経度は取得できます。非公開にする地点情報は公開用原稿から除いてください。

### 1ファイル25 MBを超える場合

このデモは、ブラウザから手動登録できるよう**公開用モデル1ファイルを25 MB未満**にする運用です。GitHubのブラウザアップロードの正確な上限は **25 MiB（26,214,400バイト）** です。通常のGitでプッシュする場合は100 MiBを超えるファイルが拒否されます。アップロード方法を変えても閲覧者が受け取るデータ量は減りません。[GitHubのファイルサイズ制限](https://docs.github.com/ja/repositories/working-with-files/managing-large-files/about-large-files-on-github)

| モデル | 公開用ファイルの作り方 |
|---|---|
| メッシュ（GLB） | 原本を保管し、複製でテクスチャの解像度・圧縮率を調整します。必要に応じてポリゴン数を減らし、GLBに再出力して容量と細部の見え方を確認します。 |
| 3DGS（PLY） | **SuperSplat Convert** の **Input Files** にPLYを入れ、出力形式に **Compressed PLY** を選びます。まず **Decimate**（間引き）をオフにして変換し、出力サイズを確認します。`作品名.compressed.ply` を `3dgs/models/` に置き、DDBの `splat_file` を `models/作品名.compressed.ply` に更新します。まだ大きい場合は、対応済みのSOG形式も試せます。[SuperSplat Convert](https://superspl.at/convert) |

必要な画質を保つと上限を超える場合は、作品ファイルを大容量配信向けのオブジェクトストレージ等に置き、DDBの `file` または `splat_file` にHTTPSの直接配信URLを記入できます。別ドメインの配信元ではPagesからの読み込みを許可するCORS設定が必要です。3DGSのURLはパスの末尾を `.ply` または `.sog` にします。

## フォルダ構成

| 用途 | メッシュ・テクスチャ版 | 3DGS版 |
|---|---|---|
| 閲覧ページ | `mesh/index.html` | `3dgs/index.html`（台帳・資料選択）、`3dgs/splat.html`（描画） |
| 台帳原稿 | [mesh/DDB.csv](mesh/DDB.csv) | [3dgs/DDB.csv](3dgs/DDB.csv) |
| モデルのアップロード先 | [mesh/models/](mesh/models/) | [3dgs/models/](3dgs/models/) |
| 台帳のファイル列と記入例 | `file` → `models/sekibo.glb` | `splat_file` → `models/sample.ply` |

リポジトリ直下の `index.html` は二つのデモへの入口です。両方の台帳を読む処理は `shared/csv.js` にあります。

## メッシュ版で資料を公開する

ポータルで「位置情報・地図あり」または「位置情報・地図なし（旧版表示）」を選びます。両方とも同じGLBとDDBを使います。旧版表示（`mesh/?map=0`）では遺跡・所在地の欄と地図を省き、解説をパネル全体に表示します。緯度・経度・ズームの列は不要です。既存の `mesh/` URLでは地図あり表示が開きます。

Googleの `<model-viewer>` でテクスチャ付きメッシュを表示します。資料を選ぶと、モデルとともに年代・出土遺跡・所蔵機関・報告書などを表示し、地図をその資料の緯度経度に移動します。Languageで日英の解説を切り替えられます。

1. GLBを `mesh/models/` にアップロードします。GLBは読み込みやすさを考え、余裕を持って1点20 MB未満を目安とします。
2. `mesh/DDB.csv` に資料の行を追加します。たとえば `mesh/models/sekibo.glb` を置いた場合、`file` 欄には **`models/sekibo.glb`** と記入します。
3. 変更をコミットし、Pagesへの反映後、メッシュ版のModel欄で追加資料を選びます。資料名・解説・地図の位置も確認します。

### 参考：OBJからテクスチャ付きGLBを作る

1. 元の `.obj`（形状）、`.mtl`（材質）、MTLが参照するテクスチャ画像をそろえます。たとえば `sekibo.obj`、`sekibo.mtl`、`sekibo_color.jpg` の3点です。画像が複数枚ある場合はすべて用意します。
2. **Mint OBJ to GLB Converter** を開き、OBJ・MTL・画像をまとめて選択します。変換はブラウザ内で行われます。このツールの入力上限は一式合計100 MiBです。[変換ツールを開く](https://mint.gg/obj-to-glb)
3. **Units in the file** でOBJを書き出したときの単位を選び、元データがZ軸上向きなら **Z is up** を選択します。変換後の **Size in meters** を資料の既知寸法と照合します。たとえば直立状態で高さ180 mmの資料なら、出力の高さ（Y）は約0.180 mです。
4. プレビューで向きと色を確認し、材質・画像を内包したGLBを保存します。テクスチャが見えない場合は、変換レポートの **Textures written** と、MTLが参照する画像のファイル名・大文字小文字を確認します。

### 参考：GLBのファイル容量を小さくする

このデモでは公開用ファイルを**25 MB未満**、GLBは余裕を持って**20 MB未満**にするのが目安です。資料の実寸は維持し、原本から公開用の複製を作ります。

1. **OptimizeGLB** にGLBを読み込ませ、**Custom** で設定します。まずメッシュの簡略化をオフにし、テクスチャが4096 px以上なら最大辺2048 pxを出発点として **Run** を押します。[軽量化ツールを開く](https://optimizeglb.com/) · [操作ガイド](https://optimizeglb.com/docs)
2. 出力容量を確認し、**Compare** で原本と同じ箇所を拡大します。石器の稜線・打面、土器の口縁や文様など、資料の観察に必要な細部が残っているかを確認します。目標容量に収まれば、その設定で保存します。
3. まだ大きい場合は、残したい特徴に応じて設定を一つずつ調整します。輪郭や凹凸を優先する場合はテクスチャの解像度や画質を下げます。彩色や銘文を優先する場合はテクスチャを維持し、メッシュの簡略化を少しずつ強めます。比較用の各版は元のGLBから作ります。
4. 採用した版を、たとえば `sekibo_web.glb` として保存し、`mesh/models/` に置きます。`mesh/DDB.csv` の `file` 欄を `models/sekibo_web.glb` に更新し、公開ビューワーでも形状とテクスチャを確認します。

## 3DGS版で資料を公開する

3DGSは、位置・広がり・向き・不透明度・色を持つガウシアンを重ねて資料の外観を表現します。このデモではSuperSplat Viewerで作品を描画します。作品台帳には作品名・作者名・素材・解説を日英で記入できます。作品を選ぶと作品名・作者名・素材・解説を表示します。作者や素材が未記入の場合、その項目は非表示になります。

1. 3DGSソフトから書き出した**バイナリのガウシアンPLY**（`.ply`）または **SOG**（`.sog`）を `3dgs/models/` にアップロードします。PLYはガウシアン属性を含む形式を使います。XYZ・RGBのみの点群PLYやポリゴンメッシュPLYは対象外です。
2. `3dgs/DDB.csv` に1行追加し、`id` と `splat_file` を記入します。たとえば、登録作品「猫又」のファイルは `3dgs/models/猫又.ply` にあるので、`splat_file` 欄には **`猫又.ply`** または **`models/猫又.ply`** と記入できます。
3. 台帳もコミットし、Pagesへの反映後、3DGS版で資料を選びます。ファイルを置くだけでは一覧に追加されません。有効な台帳行がない間は「3DGSサンプルは準備中です」と表示されます。

### SuperSplat Viewerの操作メニュー

[3DGS版](https://kotdijian.github.io/3Drepositorytest/3dgs/)を開き、「資料」で作品を選びます。作品の細部を見るには、**見たい部分をクリック → 左ドラッグで回転 → ホイールで拡大**の順に操作します。近づきすぎて作品を見失ったときは、描画領域をクリックして **F** を押すと全体が収まります。

| メニュー・操作 | 使い方 |
|---|---|
| オービットカメラ（`1`） | 作品を中心に観察します。左ドラッグで回転、右ドラッグで平行移動、ホイールでズーム。クリックで回転の中心を設定し、ダブルクリックでその位置に近づきます。 |
| フライカメラ（`2`） | 空間内を自由に移動します。標準操作では左ドラッグで見回し、`W`・`A`・`S`・`D` で前後左右に移動します。 |
| 再生／一時停止（スペース） | カメラの自動移動を開始・停止します。作品を静止した視点で見たいときに使います。 |
| 設定 | `Quality` で描画品質を調整できます。「フィット」（`F`）はシーン全体を画面に収め、「リセット」（`R`）はカメラを初期視点に戻します。 |
| 操作（`H`） | 現在のカメラモードに対応するマウス・キー操作の一覧を表示／非表示にします。 |
| 情報（`Shift + H`） | ビューワーとエンジンのバージョン、使用中の描画方式、ショートカットを確認できます。 |
| 全画面表示 | 描画領域を画面いっぱいに広げます。`Esc` で元に戻ります。 |

タッチ画面のオービット操作は、**1本指ドラッグで回転、2本指ドラッグで平行移動、ピンチでズーム**です。タップで回転の中心を決め、ダブルタップでその位置に近づきます。ウォークには歩行用の衝突データ、AR・VRには対応端末などの条件があり、表示されるメニューは作品・端末によって異なります。[SuperSplat Viewer公式操作ガイド](https://developer.playcanvas.com/user-manual/supersplat/viewer/controls/)

### 3DGS版の実装

3DGS版はGitHub Pagesの静的ページで動きます。外側のページが作品台帳と日英の解説を管理し、内側のページがSuperSplat Viewerで1作品を描画します。

1. [資料選択ページ](3dgs/index.html) が [作品台帳](3dgs/DDB.csv) を読み込み、`id` と `splat_file` のある行を一覧にします。作品を選ぶと、モデルのパスと表示言語を `content`・`lang` として描画用の `iframe` に渡します。Languageだけを切り替えたときは台帳の表示を更新し、作品の視点は維持します。
2. [描画ページ](3dgs/splat.html) がモデルを取得し、CDNから読み込んだ **SuperSplat Viewer 1.43.3** と **PlayCanvas Engine 2.24.3** で表示します。対象はガウシアンPLY（圧縮PLYを含む）とSOGです。`createViewer()` に作品観察用の設定を渡し、最初のフレームで作品全体を画面に収めます。
3. 通常はWebGPUを優先します。エラー時は「ビューワーの起動」「モデルの取得」「3D描画」の段階と詳細を表示します。「モデルの取得」でHTTP 404なら台帳のパスと実ファイル名を照合してください。「3D描画」で失敗した場合は **「WebGLで再試行」** を押すと、同じ作品をWebGLで開き直せます。[猫又をWebGLで直接開く](https://kotdijian.github.io/3Drepositorytest/3dgs/splat.html?content=models/%E7%8C%AB%E5%8F%88.ply&lang=ja&webgl=1)

## DDBの原稿書式

各デモの既存の `DDB.csv` をひな形にします。表計算ソフトで原稿を作る場合は、**1行目に列名、2行目以降に1資料1行、1セルに1項目**を入力し、「CSV UTF-8（コンマ区切り）」で保存します。

- 列名は英小文字・アンダースコアを含めて元の表記を維持します。未記入項目はセルを空欄にし、CSVを直接編集するときも、その列の区切りを残します。
- `id` は同じ台帳内で重複しない識別子です。以下の `_ja` は日本語原稿、`_en` は英語原稿を表します。
- モデルの相対パスは各デモのフォルダが起点です。先頭は `models/` とし、ファイル名の大文字・小文字まで一致させます。
- 解説は1セル内で改行せず、1行で記入します。引用符で囲んだ値の中で半角の二重引用符を表すには `""` と重ねます。

**カンマの扱い**　半角カンマ `,` はCSVの列を区切る文字です。CSVを直接編集するとき、1項目の中で語句を区切るには、日本語なら `、` や `・` を使えます。英語などで半角カンマを残す場合は、`"Hida City, Japan"` のように項目全体を二重引用符で囲みます。囲み忘れると、その後の値が隣の列にずれます。表の `title_ja`, `title_en` はそれぞれ別の列名なので、表計算ソフトでは別々のセルに入力してください。

### メッシュ版の列（29列）

| 列名 | 原稿に書く内容 |
|---|---|
| `id` / `label` | 資料選択に使う識別子／プルダウンに表示する短い名称。`label` が空欄の場合は `id` を表示 |
| `file` | GLBのパス。モデル表示に必要 |
| `title_en`, `title_ja` | 解説の見出しに使う資料名 |
| `object_type_en`, `object_type_ja` | 資料種別（例：石棒） |
| `period_en`, `period_ja` | 時代（例：縄文時代） |
| `site_en`, `site_ja` | 出土遺跡名 |
| `city_en`, `city_ja` / `prefecture_en`, `prefecture_ja` / `country_en`, `country_ja` | 遺跡所在地の市区町村／都道府県／国 |
| `report_en`, `report_ja` / `report_url` / `figure` | 報告書名／報告書の公開URL／掲載図番号 |
| `institution_en`, `institution_ja` | 所蔵・展示機関名 |
| `description_en`, `description_ja` / `source_url` | 資料の解説文／元の3Dデータの公開ページURL |
| `lat`, `lon` / `zoom` | 遺跡の緯度・経度（十進度）／地図のズームレベル（整数、空欄時は13）。地図を資料の位置に更新するには緯度・経度の両方を記入 |

記入例は登録済みの塩屋金精神社遺跡出土石棒です。同じ台帳に追加する際は、新しい資料のIDと内容に置き換えてください。

```csv
id,label,file,title_en,title_ja,object_type_en,object_type_ja,period_en,period_ja,site_en,site_ja,city_en,city_ja,prefecture_en,prefecture_ja,country_en,country_ja,report_en,report_ja,report_url,figure,institution_en,institution_ja,description_en,description_ja,source_url,lat,lon,zoom
shioya,ShioyaKinseiJinja-Sekibo,models/ea510ce736104fbbb5f63a47f235a4a3.glb,ShioyaKinseiJinja-Sekibo,塩屋金精神社遺跡出土石棒,Sekibo,石棒,Jomon Age,縄文時代,ShioyaKinseiJinja Site,塩屋金精神社遺跡,Hida City,飛騨市,Gifu,岐阜,Japan,日本,Excavation report of ShioyaKinseiJinja Site Loc.A,『塩屋金清神社遺跡（Ａ地点）発掘調査報告書』,https://sitereports.nabunken.go.jp/ja/13137,Fig.79-11,Hida-Miyagawa Archaeology and Folklore Museum,飛騨市飛騨みやがわ考古民俗館,"Sekibo from ShioyaKinseiJinja Site, Hida City, Gifu Prefecture.",岐阜県飛騨市宮川町塩屋金精神社遺跡出土の石棒,https://sketchfab.com/3d-models/2000a79-11-ea510ce736104fbbb5f63a47f235a4a3,36.39130998401390,137.18404173771100,16
```

### 3DGS版の列（10列）

作品台帳は [3dgs/DDB.csv](3dgs/DDB.csv)、モデルの配置先は [3dgs/models/](3dgs/models/) です。表の順に原稿を用意します。

| 列名 | 原稿に書く内容 |
|---|---|
| `id` | 作品ごとに一意の識別子。必須。`0001` のように先頭にゼロを含む場合、表計算ソフトでは文字列として扱います。 |
| `splat_file` | ガウシアンPLYまたはSOGのパス。必須。ファイル名のみの場合は `3dgs/models/` 内を参照します。相対パスの場合は `3dgs/` が起点です。例：`models/猫又.ply` |
| `title_ja`, `title_en` | 資料選択欄と見出しに表示する作品名。例：猫又／Nekomata (Mythical two-tailed cat) |
| `creator_ja`, `creator_en` | 作者名の日本語・英語表記。 |
| `material_ja`, `material_en` | 素材の日本語・英語表記。複数の素材を記す例：`木質粘土/石粉粘土/ポリパテ` |
| `description_ja`, `description_en` | 作品またはシーンの解説文。セル内は1行で記入します。 |

**「猫又」の記入例**。台帳の先頭行を基に、モデルのパスを実際の配置先に合わせた例です。作者・素材・解説が未記入でも、末尾の6つの空欄を含む10列を保ちます。

```csv
id,splat_file,title_ja,title_en,creator_ja,creator_en,material_ja,material_en,description_ja,description_en
0001,models/猫又.ply,猫又,Nekomata (Mythical two-tailed cat),,,,,,
```

**半角カンマの扱い**　CSVを直接編集する場合、半角カンマは列の区切りです。英語の素材をカンマで列挙するなら、`"Wood clay, stone powder clay, polyester putty"` のように値全体を半角の二重引用符で囲むと、3種類の素材が1つの `material_en` セルに収まります。スラッシュ `/` や日本語の読点 `、` はそのまま使えます。

ビューワーは作品名・作者名・素材・解説を選択言語で表示し、その欄が空ならもう一方の言語を使います。作品名が日英とも空なら `id` を表示します。

## DDBをカスタマイズするときのコード修正

列の順序はデータと一緒に移動できます。内部管理用の列を追加するだけならコードの修正は不要です。列名はプログラムが値を取り出すキーなので、画面上の見出しだけ変えたい場合は表示ラベルを編集します。列名を変更する場合は、CSVのヘッダーとその列を読むコードを同じコミットで更新します。

| 変更したい箇所 | 修正するファイルと処理 |
|---|---|
| メッシュ版のプルダウン・識別子 | [mesh/index.html](mesh/index.html) の `setupModelSelector()` が `label` と `id` を使います。`id` を改名するなら、資料選択・言語切替のイベント内の `model.id` も更新します。 |
| メッシュ版のモデル・解説・地図 | 同ファイルの `showModel()` が `viewer.src = model.file` と解説表を設定します。`_ja`・`_en` は `suffix` で切り替えます。座標列は `updateMap()` の `model.lat`・`model.lon`・`model.zoom` を変更します。 |
| 3DGS版の作品情報 | [3dgs/index.html](3dgs/index.html) の `refresh()` が `local(row, "title")` などで言語別の列を読み、作者・素材を表示します。見出しと値の表示先は同ファイルの `aside` 内にあります。 |
| 3DGS版のファイル列・識別子 | 同ファイルの `load()` が `row.id && row.splat_file` で登録行を選び、`refresh()` が選択した行のパスを描画ページに渡します。`splat_file` を改名したら両方の参照を更新します。`id` を改名した場合も一覧と作品名の代替表示を含め全参照を更新します。 |

**例1：メッシュ版に収蔵番号を追加する。** `mesh/DDB.csv` に `accession_no` 列を追加し、`showModel()` の解説表テンプレート内に次の1行を加えます。入力値は既存の `escapeHTML()` を通します。

```html
<tr><th>${label("Accession no.", "収蔵番号")}</th><td>${escapeHTML(model.accession_no)}</td></tr>
```

**例2：3DGS版の作者列を改名する。** ヘッダーを `creator_ja,creator_en` から `artist_ja,artist_en` に変更したら、`refresh()` の表示項目のキーも `creator` から `artist` に変更します。このキーはHTML要素のIDにも使われるので、`aside` 内の `creator-row`・`creator-label`・`creator` をそれぞれ `artist-row`・`artist-label`・`artist` にそろえます。変更後は日英の表示、片方の言語が空欄の作品、別作品への切替を確認します。通常の列追加・改名では共有CSVパーサー `shared/csv.js` の編集は不要です。

## 次期実装予定

次期実装では **BagIt形式（RFC 8493）** への対応を予定しています。資料ファイルとチェックサム一覧をパッケージとして扱い、受け渡し時に内容を検証できるようにするための計画です。現行版はDDBとモデルファイルを個別に登録する方式です。[BagIt仕様（RFC 8493）](https://www.rfc-editor.org/rfc/rfc8493)

## 自分のGitHub Pagesで公開する

1. このリポジトリの **Fork → Create fork** で自分のアカウントにコピーします。[GitHubのフォーク手順](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)
2. コピー先で該当する `models/` フォルダを開き、**Add file → Upload files** でモデルをアップロードします。対応する台帳も更新し、変更を `main` にコミットします。
3. **Settings → Pages → Build and deployment** で **Deploy from a branch** を選び、ブランチを **main**、フォルダを **/ (root)** に設定して保存します。
4. Pagesに表示される公開URLを開き、ポータルから各デモに移動します。
