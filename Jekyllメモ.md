# はじめに
Jekyllでは、ウェブサイトを生成するための特定の**フォルダ構成**と**ファイル名のルール**があります。  A
これらは設定というよりも規約に近いもので、これらのルールに従うことでJekyllは正しくコンテンツを認識し、ウェブサイトを構築できます。

[公式サイトのドキュメント](https://jekyllrb-ja.github.io/docs/)

---
# フォルダ構成のルール
以下に、Jekyllでよく使われる主要なフォルダとその役割を説明します。

```
Top (サイトのルートディレクトリ)
├── _posts      # ブログ記事など、日付ベースのコンテンツを配置します。
├── _includes   # ヘッダー、フッター、サイドバーなど、複数のページで再利用するHTMLの部品を配置します。
├── _layouts    # 各ページの構造を定義するHTMLテンプレートを格納します。コンテンツはこれらのレイアウトに組み込まれます。
├── _site       # Jekyllによって生成される最終的な静的サイトのファイルがここに格納されます。このフォルダの内容はJekyllが実行されるたびに上書きされるため、バージョン管理の対象外とします。
└── assets      # 画像、CSSファイル、JavaScriptファイルなど、サイトで使用する静的なリソースを置く場所です。
```

---
## _layoutsフォルダのルール
`_layouts`フォルダには、サイトの各ページの基本的な構造を定義するHTMLファイル（テンプレート）を配置します。  
例えば、ブログ記事用、固定ページ用など、異なるレイアウトを作成できます。

* **ファイル形式**: 通常、`.html`または`.liquid`の拡張子を持つファイルです。  
* **Liquidテンプレートエンジン**: `_layouts`内のファイルはLiquidテンプレートエンジンを使用できます。これにより、コンテンツの挿入（`{{ content }}`）、変数（`{{ page.title }}`）、条件分岐、繰り返し処理などを記述できます。  
* **ネストされたレイアウト**: レイアウトは互いを継承できます。例えば、`post`レイアウトが`default`レイアウトを継承する、といった設定が可能です。これはレイアウトファイルのFront Matterで`layout: default`のように指定します。

**例:**

**`_layouts/default.html`**

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <title>{{ page.title }}</title>
    <link rel="stylesheet" href="/assets/css/style.css">
</head>
<body>
    <header>
        <h1><a href="/">私のJekyllサイト</a></h1>
    </header>
    <main>
        {{ content }}
    </main>
    <footer>
        <p>&copy; {{ site.time | date: "%Y" }} 私のサイト</p>
    </footer>
</body>
</html>
```

**`_layouts/post.html`**

```html
---
layout: default
---
<article>
    <h2>{{ page.title }}</h2>
    <p>公開日: {{ page.date | date: "%Y年%m月%d日" }}</p>
    <div>
        {{ content }}
    </div>
</article>
```

---
## _postsフォルダのルール
`_posts`フォルダには、ブログ記事やニュースリリースなど、日付ベースで管理したいコンテンツファイルを配置します。

* **ファイル名形式**: ファイル名は**`YYYY-MM-DD-タイトル.拡張子`**の形式である必要があります。
    * `YYYY`: 年 (4桁)
    * `MM`: 月 (2桁)
    * `DD`: 日 (2桁)
    * `タイトル`: 半角ハイフン (`-`) で区切られたタイトル。URLにも反映されます。
    * `拡張子`: `.md` (Markdown) または `.html`
* **Front Matter**: 各記事ファイルの先頭には、YAML形式の**Front Matter**を記述する必要があります。
これにより、レイアウト、タイトル、カテゴリ、タグなどのメタデータを定義します。
    ```yaml
    ---
    layout: post
    title: "私の初めてのJekyll記事"
    date: 2023-04-01 10:00:00 +0900
    categories: [Jekyll, Web開発]
    tags: [ブログ, Markdown]
    ---
    ```
このとき、`layout` は `_layouts` フォルダ以下のファイル名を指定することでページレイアウトを設定しています。

* **コンテンツ**: Front Matterの後に、記事の本文をMarkdownまたはHTMLで記述します。

**例:**

**`_posts/2023-04-01-my-first-jekyll-post.md`**

```markdown
---
layout: post
title: "私の初めてのJekyll記事"
date: 2023-04-01 10:00:00 +0900
categories: [Jekyll, Web開発]
tags: [ブログ, Markdown]
---

これは私のJekyllを使った初めてのブログ記事です。
[Markdown](https://www.markdownguide.org/)で書かれています。

- ポイント1
- ポイント2

## サブタイトル

さらに詳細な内容をここに記述します。
```

# pageとpost
JekyllにおけるPage（ページ）とPost（ポスト）は、それぞれ異なる用途とルールを持っています。

特徴 | Post（ポスト） | Page（ページ）
-- | -- | --
用途 | ブログ記事、ニュース、お知らせなど、時系列で管理されるコンテンツ | 会社概要、お問い合わせ、プライバシーポリシーなど、静的で独立したコンテンツ
ファイル名 | YYYY-MM-DD-タイトル.md の形式が必須 | 自由なファイル名（例: about.md, contact.html）
保存場所 | 必ず_postsディレクトリ内 | サイトのルートディレクトリまたは任意のサブディレクトリ
URL | デフォルトで日付を含むURLが生成される（例: /2023/04/01/my-post.html） | デフォルトでファイル名に応じたURLが生成される（例: /about.html）
特徴 | ブログ機能と密接。最新記事リスト、アーカイブ、RSSフィードに利用される | 独立したコンテンツ。サイトの固定的な情報や階層構造の一部として機能する
