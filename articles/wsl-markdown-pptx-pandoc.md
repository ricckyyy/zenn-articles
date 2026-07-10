---
title: "WSL環境でMarkdownをsudoなしでPowerPoint(pptx)に変換する"
emoji: "📊"
type: "tech"
topics: ["wsl", "pandoc", "powerpoint", "markdown"]
published: true
---

## はじめに

前回の記事でMarkdownをPDF化する方法を紹介しましたが、
同じMarkdownを**PowerPoint(pptx)**にも変換したくなりました。

VS Codeの`Markdown PDF`拡張機能はPDF/HTML/PNG/JPEGには対応していますが、pptxは非対応です。
この記事では、sudoが使えない・使いたくない環境でもpptx変換ができる方法をまとめます。

## 選択肢の比較

Markdown→pptx変換には主に2つの方向性があります。

| 比較項目 | pandoc | Marp |
| --- | --- | --- |
| 既存記事をそのまま変換 | ◎ 見出しで自動分割 | △ 手動でのスライド化が必要 |
| pptxのテキスト編集可否 | ◎ 編集可能なテキスト | △ 画像埋め込み（要LibreOffice） |
| VS Code内でのライブプレビュー | なし | ◎ あり |
| 見た目のデザイン性 | 簡素 | ◎ テーマ豊富 |

Marpは新規にスライドをデザインして作る用途に向いていますが、
**既存のZenn記事をそのままpptx化する**という今回の目的にはpandocの方が手間がかかりません。

## 解決策：pandocを導入する

sudoが使える環境であれば、`apt install`で入れるのが最も簡単です。

```bash
sudo apt update
sudo apt install -y pandoc
```

sudoが使えない・使いたくない場合は、GitHub Releasesの自己完結型バイナリを
ユーザー領域に展開する方法があります。以降ではこちらの手順を説明します。

| | `apt install pandoc` | ポータブルバイナリ |
| --- | --- | --- |
| 必要権限 | sudo | 不要 |
| バージョン | ディストリのリポジトリ次第（やや古いことが多い） | GitHub Releasesの最新版を選べる |
| アップデート | `apt upgrade`で自動 | 手動で入れ替え |
| システムへの影響 | システム全体にインストール | ユーザー領域のみ |

### sudoなしでの導入手順

#### 1. ポータブル版バイナリをダウンロード

pandocはGitHub Releasesで自己完結型（依存ライブラリ不要）のLinuxバイナリを配布しているため、
`apt install`せずユーザー領域に展開するだけで使えます。

```bash
mkdir -p ~/.local/pandoc && cd ~/.local/pandoc
curl -sL -o pandoc.tar.gz \
  "https://github.com/jgm/pandoc/releases/download/3.5/pandoc-3.5-linux-amd64.tar.gz"
tar -xzf pandoc.tar.gz --strip-components=1
```

#### 2. PATHに追加

```bash
echo 'export PATH="$HOME/.local/pandoc/bin:$PATH"' >> ~/.bashrc
export PATH="$HOME/.local/pandoc/bin:$PATH"
```

#### 3. 動作確認

```bash
pandoc --version
```

```text
pandoc 3.5
Features: +server +lua
Scripting engine: Lua 5.4
```

## 使い方

```bash
pandoc articles/xxx.md -t pptx -o output.pptx --slide-level=2
```

`--slide-level=2`は、Markdownの見出しレベルのうち**どのレベルでスライドを区切るか**を指定するオプションです。

- `#`（レベル1見出し）: タイトルスライド扱い
- `##`（レベル2見出し）: 新しいスライドの区切り

指定しない場合、pandocはドキュメント内の見出し構成から自動で判断しますが、
意図した通りに分割されないことがあるため明示しておくのが安全です。

## 変換結果の確認

生成されたpptxはZIP形式なので、中身のXMLを覗けばスライドごとのテキストを直接確認できます。

```bash
python3 -c "
import zipfile, re
with zipfile.ZipFile('output.pptx') as z:
    names = sorted(
        [n for n in z.namelist() if re.match(r'ppt/slides/slide\d+\.xml\$', n)],
        key=lambda n: int(re.search(r'\d+', n).group())
    )
    for n in names:
        data = z.read(n).decode('utf-8')
        texts = re.findall(r'<a:t>(.*?)</a:t>', data)
        print(n, '=>', ' / '.join(texts)[:120])
"
```

見出しごとにスライドが分かれ、本文もテキストとして埋め込まれていることが確認できます。

## 注意点

- **frontmatter（Zennのtitle/emoji等）はpandocのYAMLメタデータとして解釈される**
  タイトルには使われますが、`emoji`や`topics`などZenn固有のキーはそのまま無視されます。
- **mermaidコードブロックは図として描画されない**
  PDF変換時はブラウザ上でmermaid.jsが実行されSVG化されましたが、
  pandocのpptx変換にはブラウザを介する仕組みがないため、コードがそのままテキスト表示になります。
  図としてスライドに入れたい場合は、あらかじめ画像化してから埋め込む必要があります。

## まとめ

WSL環境でMarkdownをPowerPointに変換するには、pandocのポータブルバイナリをユーザー領域に
展開するのが最も手軽です。

- sudo不要（apt installせずGitHub Releasesのtar.gzを展開するだけ）
- 見出しで自動的にスライドが分割される
- 生成されるテキストは編集可能な本物のpptxコンテンツ

見た目にこだわった資料を一から作りたい場合はMarpの方が向いていますが、
「今ある記事をサクッとスライド化したい」という用途にはpandocが最適です。

## 参考リンク

- [Pandoc User's Guide - Slide shows](https://pandoc.org/MANUAL.html#slide-shows)
- [Pandoc Releases - GitHub](https://github.com/jgm/pandoc/releases)
- [Marp for VS Code - Marketplace](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
