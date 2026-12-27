# Offset Shadow テックアイコン

[English README](./README.md)

白い角丸タイルの背後にカテゴリ色のオフセットシャドウを置いた、ツール非依存のテックアイコン集です。単体 SVG はラベルなしの正方形タイルなので、Excalidraw 以外の Figma / draw.io / Miro / PowerPoint / Googleスライド / GitHub でもフォント環境に左右されず描けます。あわせて、アイコンを囲む構成図用のコンテナ枠も収録しています。

![全アイコンのプレビュー](./previews/all.png)

![構成図用コンテナ枠のプレビュー](./previews/containers.png)

**カタログサイト:** [https://tatemaru.github.io/sketch-tech-icons/](https://tatemaru.github.io/sketch-tech-icons/)  
同じカタログは、このリポジトリの [index.html](./index.html) からも開けます。

## 収録内容

| パス | 内容 |
| --- | --- |
| `svg/<category>/<id>.svg` | Offset Shadow 付き単体 SVG（全 377 アイコン） |
| `svg/containers/<id>.svg` | 構成図用コンテナ枠の単体 SVG（全 14 枠） |
| `excalidraw/<category>.excalidrawlib` | カテゴリ別 Excalidraw ライブラリ |
| [`excalidraw/containers.excalidrawlib`](./excalidraw/containers.excalidrawlib) | コンテナ枠ライブラリ |
| [`excalidraw/all.excalidrawlib`](./excalidraw/all.excalidrawlib) | 全アイコンとコンテナ枠入りライブラリ |
| `previews/` | カテゴリ別および全体の一覧プレビュー |
| `manifest.json` | カテゴリ・アイコン・相対パスの一覧 |
| [`index.html`](./index.html) | 検索・カテゴリ絞り込み・SVGコピー／ダウンロードができる静的カタログ |

### ライブラリのダウンロード

- [全アイコンとコンテナ枠（`all.excalidrawlib`）](./excalidraw/all.excalidrawlib)
- [コンテナ枠（`containers.excalidrawlib`）](./excalidraw/containers.excalidrawlib)

カテゴリ別ライブラリ:

- [汎用アーキテクチャパーツ](./excalidraw/general.excalidrawlib) (`general`)
- [言語・フレームワーク](./excalidraw/languages.excalidrawlib) (`languages`)
- [Webサーバー・プロキシ・メッセージング](./excalidraw/web-middleware.excalidrawlib) (`web-middleware`)
- [データベース・キャッシュ・検索](./excalidraw/databases.excalidrawlib) (`databases`)
- [コンテナ・CI/CD・オブザーバビリティ](./excalidraw/devops-infra.excalidrawlib) (`devops-infra`)
- [クラウドプラットフォーム・主要サービス](./excalidraw/cloud.excalidrawlib) (`cloud`)
- [AWSサービス](./excalidraw/aws.excalidrawlib) (`aws`)
- [Google Cloudサービス](./excalidraw/gcp.excalidrawlib) (`gcp`)
- [Azureサービス](./excalidraw/azure.excalidrawlib) (`azure`)
- [OS・Linuxディストリビューション](./excalidraw/os.excalidrawlib) (`os`)
- [SaaS・開発ツール](./excalidraw/saas-tools.excalidrawlib) (`saas-tools`)
- [AI・LLM・機械学習](./excalidraw/ai-ml.excalidrawlib) (`ai-ml`)

## カテゴリ

| ID | 内容 | 件数 | シャドウ色 |
| --- | --- | ---: | --- |
| `general` | 汎用アーキテクチャパーツ | 20 | `#cbd5e1` |
| `languages` | 言語・フレームワーク | 40 | `#74c0fc` |
| `web-middleware` | Webサーバー・プロキシ・メッセージング | 32 | `#63e6be` |
| `databases` | データベース・キャッシュ・検索 | 35 | `#ffc078` |
| `devops-infra` | コンテナ・CI/CD・オブザーバビリティ | 36 | `#d0bfff` |
| `cloud` | クラウドプラットフォーム・主要サービス | 12 | `#99e9f2` |
| `aws` | AWSサービス | 85 | `#ffb4a2` |
| `gcp` | Google Cloudサービス | 22 | `#c7d2fe` |
| `azure` | Azureサービス | 22 | `#99f6e4` |
| `os` | OS・Linuxディストリビューション | 18 | `#d9f99d` |
| `saas-tools` | SaaS・開発ツール | 19 | `#fecdd3` |
| `ai-ml` | AI・LLM・機械学習 | 36 | `#f5d0fe` |
| `containers` | Containers | 14 | `#cbd5e1` |

## 使い方

### Excalidraw

1. [Excalidraw](https://excalidraw.com/) を開く
2. ライブラリパネルから「ライブラリを読み込む」を選ぶ
3. [`excalidraw/all.excalidrawlib`](./excalidraw/all.excalidrawlib) またはカテゴリ別ファイルを指定する

読み込んだアイコンは白いタイル、カテゴリ色シャドウ、線画グリフ、ラベルがセットになっています。コンテナ枠は [`excalidraw/containers.excalidrawlib`](./excalidraw/containers.excalidrawlib) を読み込み、キャンバス上でリサイズして使います。

### Figma

1. `svg/<category>/<id>.svg` をキャンバスへドラッグ＆ドロップする
2. 必要なら拡大・縮小する。SVG はベクターのまま編集できます
3. ラベルが必要な場合は、Figma 側でテキストを別途置く

### draw.io / diagrams.net

1. **ファイル → インポート**、またはキャンバスへ SVG をドロップする
2. 図形として配置し、コネクタでつなぐ

### Miro

ボードへ SVG ファイルをドロップするか、画像としてアップロードします。

### PowerPoint / Googleスライド

1. `svg/<category>/<id>.svg` をスライドへ挿入する
2. PowerPoint では挿入後に「図形に変換」すると、色やサイズをさらに調整できます
3. 単体 SVG に文字は含まれないため、スライド側のフォント設定でラベルが崩れることはありません

### GitHub / Markdown

```md
![PHP](./svg/languages/php.svg)
```

## GitHub Pages

カタログは [https://tatemaru.github.io/sketch-tech-icons/](https://tatemaru.github.io/sketch-tech-icons/) から開けます。

このディレクトリをリポジトリのルート（または `/docs`）として公開すると、`index.html` がカタログサイトになります。リンクはすべて相対パスなので、`https://<user>.github.io/<repo>/` のようなサブパス公開でも動作します。検索欄ではアイコン名・ID・カテゴリに加え、`k8s` や `pg` などの略称でも絞り込めます。検索状態は `?q=` と `?category=` で共有できます。

## ライセンスと帰属

- **[Simple Icons](https://simpleicons.org/)** の SVG データは [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) です。パッケージ自体のライセンスと、各ブランドの商標・ガイドラインは [Simple Icons Disclaimer](https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md) を確認してください。CC0 はブランドロゴの商標権を放棄するものではありません。
- **[Devicon](https://github.com/devicons/devicon)** 由来の SVG は [MIT License](https://github.com/devicons/devicon/blob/master/LICENSE) です。
- PHP、Nginx、Apache、MySQL、PostgreSQL、Redis、AWS、Azure などの名称・ロゴは各権利者の商標です。アイコンは識別のための参照用途であり、各ブランドとの提携や推奨を示すものではありません。
