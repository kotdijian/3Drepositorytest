# 文化遺産の3D公開デモ · 3Drepositorytest

文化財の3DデータをGitHub Pagesで公開するためのデモです。飛騨市の縄文石棒を収録したメッシュ版と、ガウシアンスプラッティング（3DGS）版を選べます。各デモが独自の資料台帳を読み込むので、扱う遺跡・博物館や資料の件数はそれぞれ自由に設定できます。

[公開ポータル](https://kotdijian.github.io/3Drepositorytest/) ・ [メッシュ版](https://kotdijian.github.io/3Drepositorytest/mesh/) ・ [3DGS版](https://kotdijian.github.io/3Drepositorytest/3dgs/)

**English.** This repository contains two independent cultural heritage demos. The mesh viewer displays textured GLB models with bilingual catalogue records and a site map. The Gaussian splat viewer displays Gaussian PLY or SOG files with bilingual titles, sites, museums and descriptions. Each demo reads its own UTF-8 catalogue. Upload a model to the corresponding `models/` directory, then add one row to that demo’s catalogue using a relative path such as `models/sample.ply`.

## フォルダ構成

| 用途 | メッシュ・テクスチャ版 | 3DGS版 |
|---|---|---|
| 閲覧ページ | `mesh/index.html` | `3dgs/index.html`（台帳・資料選択）、`3dgs/splat.html`（描画） |
| 台帳原稿 | [mesh/DDB.csv](mesh/DDB.csv) | [3dgs/DDB.csv](3dgs/DDB.csv) |
| モデルのアップロード先 | [mesh/models/](mesh/models/) | [3dgs/models/](3dgs/models/) |
| 台帳のファイル列と記入例 | `file` → `models/sekibo.glb` | `splat_file` → `models/sample.ply` |

リポジトリ直下の `index.html` は二つのデモへの入口です。両方の台帳を読む処理は `shared/csv.js` にあります。

## メッシュ版で資料を公開する

Googleの `<model-viewer>` でテクスチャ付きメッシュを表示します。資料を選ぶと、モデルとともに年代・出土遺跡・所蔵機関・報告書などを表示し、地図をその資料の緯度経度に移動します。Languageで日英の解説を切り替えられます。

1. GLBを `mesh/models/` にアップロードします。このデモのファイルサイズの目安は1点20 MB未満です。
2. `mesh/DDB.csv` に資料の行を追加します。たとえば `mesh/models/sekibo.glb` を置いた場合、`file` 欄には **`models/sekibo.glb`** と記入します。
3. 変更をコミットし、Pagesへの反映後、メッシュ版のModel欄で追加資料を選びます。資料名・解説・地図の位置も確認します。

## 3DGS版で資料を公開する

3DGSは、位置・広がり・向き・不透明度・色を持つガウシアンを重ねて資料の外観を表現します。このデモではSuperSplat Viewerで描画し、資料選択欄の横に遺跡名・館名・解説を表示します。

1. 3DGSソフトから書き出した**バイナリのガウシアンPLY**（`.ply`）または **SOG**（`.sog`）を `3dgs/models/` にアップロードします。PLYはガウシアン属性を含む形式を使います。XYZ・RGBのみの点群PLYやポリゴンメッシュPLYは対象外です。
2. `3dgs/DDB.csv` に1行追加し、`id` と `splat_file` を記入します。たとえば `3dgs/models/sample.ply` を置いた場合は **`models/sample.ply`** と記入します。
3. 台帳もコミットし、Pagesへの反映後、3DGS版で資料を選びます。ファイルを置くだけでは一覧に追加されません。有効な台帳行がない間は「3DGSサンプルは準備中です」と表示されます。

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

| 列名 | 原稿に書く内容 |
|---|---|
| `id` | 資料の識別子。必須 |
| `splat_file` | ガウシアンPLYまたはSOGのパス。必須 |
| `title_ja`, `title_en` | 資料選択欄と見出しに表示する資料名 |
| `site_ja`, `site_en` | 資料に対応する遺跡名 |
| `museum_ja`, `museum_en` | 資料に対応する博物館・所蔵館名 |
| `description_ja`, `description_en` | 資料またはシーンの解説文 |

**CSVを直接編集するときのカンマの扱い**：半角カンマ `,` は列の区切りです。資料名・館名・解説などの値に半角カンマを含める場合は、下の `museum_en` の例 `"Sample Museum, Japan"` のように、値全体を半角の二重引用符で囲みます。囲まずに書くと、それ以降の値が別の列にずれます。日本語の読点 `、` はそのまま使えます。

3DGS版では日英のどちらか一方が空欄なら、項目ごとにもう一方の原稿を表示します。両方の資料名が空欄なら `id` を表示します。次は架空の記入例です。実際にアップロードしたファイル名と資料情報に置き換えてください。

```csv
id,splat_file,title_ja,title_en,site_ja,site_en,museum_ja,museum_en,description_ja,description_en
demo01,models/sample.ply,展示室の土器,Pottery on display,サンプル遺跡,Sample site,サンプル博物館,"Sample Museum, Japan",土器の口縁部と胴部を撮影した3DGS。,Gaussian splat of the rim and body of a pottery vessel.
```

## 自分のGitHub Pagesで公開する

1. このリポジトリの **Fork → Create fork** で自分のアカウントにコピーします。[GitHubのフォーク手順](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)
2. コピー先で該当する `models/` フォルダを開き、**Add file → Upload files** でモデルをアップロードします。対応する台帳も更新し、変更を `main` にコミットします。
3. **Settings → Pages → Build and deployment** で **Deploy from a branch** を選び、ブランチを **main**、フォルダを **/ (root)** に設定して保存します。
4. Pagesに表示される公開URLを開き、ポータルから各デモに移動します。
