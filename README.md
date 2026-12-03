# 3Drepositorytest
Two independent GitHub Pages demos for cultural heritage. [Open the portal](https://kotdijian.github.io/3Drepositorytest/).

#### Basic Concept
organising a simple web 3D model viewer with database for cultural heritage and museum collection  
based on web browsers, compatibility is not tested, but at least Google Chrome and Microsoft Edge are OK  
Mesh viewer: using Google ["<"model-viewer">"](https://modelviewer.dev/)
3D models: mesh-texture models in .glb format, should be less than 20MB per file  
Mesh files and catalogue: `mesh/models/` and `mesh/DDB.csv`. Gaussian splats: upload a binary Gaussian PLY or SOG to `3dgs/models/`, then add its path (e.g. `models/sample.ply`) to `splat_file` in `3dgs/DDB.csv`. Each demo has its own catalogue (UTF-8 CSV).

#### optional  
- model selector
- language selector (for description)


[Mesh demo (Hida Sekibo)](https://kotdijian.github.io/3Drepositorytest/mesh/)

---

# 3Dリポジトリテスト
3Dモデル閲覧プラットフォームをGithubPagesから生成します  

#### 基本コンセプト
文化財・博物館資料向けのウェブベースのシンプルなモデルビューワーです  
Webブラウザ上で動作します。少なくともGoogle Chrome、Microsoft Edgeでの動作を確認しています  
Google ["<"model-viewer">"](https://modelviewer.dev/) で構築されています  
3Dモデルは.glb形式のメッシュ-テクスチャモデルです。1ファイルあたり20MB未満とします
説明文のデータベースは.csv形式、文字コードはUTF-8とします

#### 追加的機能
- プルダウンメニューによるモデル選択
- プルダウンメニューによる言語選択（日本語・英語）

[Mesh demo (Hida Sekibo)](https://kotdijian.github.io/3Drepositorytest/mesh/)

## 二つのデモとサンプルの追加
ポータル（`index.html`）から各デモを選択します。資料台帳とモデルの保管場所はデモごとに独立しています。

| デモ | 台帳 | モデルの配置先 | 台帳に記入するパスの例 |
|---|---|---|---|
| メッシュ・テクスチャ | `mesh/DDB.csv` | `mesh/models/` | `file` に `models/sekibo.glb` |
| ガウシアンスプラッティング | `3dgs/DDB.csv` | `3dgs/models/` | `splat_file` に `models/sample.ply` |

### 3DGS資料を手動で追加する
1. バイナリのガウシアンPLYまたはSOGを `3dgs/models/` にアップロードします。PLYは不透明度・スケール・回転などを記録した3DGS用のものを使用します。
2. `3dgs/DDB.csv` に1資料1行で追記します。必須列は一意の `id` と `splat_file` です。タイトル、遺跡名、館名、説明には日本語・英語の列があります。
3. たとえばファイル名が `sample.ply` なら次の行をヘッダーの下に追加し、資料名などを実際の内容に置き換えます。

   ```csv
   sample,models/sample.ply,資料名,Sample title,遺跡名,Site name,館名,Museum name,資料の説明,Description
   ```

台帳がヘッダーのみの間は「3DGSサンプルは準備中です」と表示します。

## メッシュ版の使い方とGitHub Pagesの設定
1. このリポジトリをForkします（[どうやって?](https://docs.github.com/ja/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)）
2. Ownerは自分のアカウント (このリポジトリをForkする先) を指定します
3. Forkしたリポジトリには別の名前を与えることもできます (デフォルトはFork元の名前です)
4. **Create Fork** をクリックします
5. Forkしたリポジトリを開きます (自分のアカウントのプロフィールページにあります)
6. **mesh/models** フォルダを開き、右上の**Add File**ボタンから**Upload files**を選択
7. 公開したいGLBファイルをアップロードします (1ファイルあたり20MB以下)
8. Commit message (例: Add my 3D model) を入力後、**Commit Changes** ボタンをクリックします
9. GLBのパスを `models/ファイル名.glb` の形式で控えます
10. **mesh/DDB.csv** の `file` 欄にGLBのパスを記入するか、外部でDDB.csvファイルを新たに作成しアップロードします
11. Forkしたリポジトリのトップに戻り、メニューバーの **Settings** をクリックします
12. 左側メニューカラムの **Pages** をクリックします
13. **Build and Deployment** を以下のとおり設定します (デフォルトの設定です)

    - Source = Deploy from a branch
    - select branch = main/ select folder = root
14. 上部の **Your site is live at** https://###.github.io/~~/ にURLが表示されます (###は自分のアカウント、~~はリポジトリ名です)
15. 上記のURLを開くと、ビューワーページを閲覧・操作できます (なおGithub pageの反映まで時間がかかる場合があります)
