---
title: "WSL環境でMarkdown PDF拡張機能のPuppeteer起動エラーを解決する"
emoji: "📄"
type: "tech"
topics: ["wsl", "vscode", "puppeteer", "markdown", "mermaid"]
published: true
---

## はじめに

VS Codeの`Markdown PDF`拡張機能（作者: yzane）を使ってMarkdownをPDF化しようとしたところ、WSL環境で以下のエラーが発生しました。

```text
Error: Failed to launch the browser process: Code: 21
stderr: TROUBLESHOOTING:
https://pptr.dev/troubleshooting
ERROR: exportPdf()
```

原因を調べたところ、複数の要因が重なっていました。この記事では原因の切り分けと、sudoが使えない・使いたくない場合も含めた解決手順をまとめます。

## 原因

`Markdown PDF`拡張機能は内部で`puppeteer-core`を使っており、Chrome/Chromium本体は自分でバンドルしません。つまり、以下が揃っていないと動きません。

1. **Chrome/Chromium本体そのもの** — このWSL環境には最初から入っていなかった
2. **zipの展開手段** — Chromeのダウンロードは成功しても、展開に使う`unzip`コマンドが無いと失敗する
3. **Chrome実行に必要な共有ライブラリ** — `libnss3`や`libasound2`など、ヘッドレスChromeが依存するライブラリが不足していた
4. **拡張機能への実行パスの通知** — Chromeを用意しても、拡張機能の設定`markdown-pdf.executablePath`で場所を教えないと見つけてもらえない

## 解決策

### 1. Chrome本体をユーザー領域にインストール（sudo不要）

Puppeteerの`@puppeteer/browsers`を使うと、システムに触らずユーザーのキャッシュディレクトリ（`~/.cache/puppeteer`）にChromeを取得できます。

```bash
mkdir pdftool && cd pdftool
npm init -y
npm install puppeteer
```

### 2. zip展開ライブラリの追加

`unzip`コマンドが無い環境では、ダウンロードしたzipの展開時に以下のエラーになります。

```text
Extraction failed: no zip archiver is available.
Install `unzip` (or `tar.exe`/Powershell on Windows), or
add the optional `yauzl` dependency.
```

`unzip`をapt installできない場合は、純JS製の`yauzl`を追加するだけで解決します。

```bash
npm install yauzl
```

### 3. Chromeのダウンロード実行

```bash
npx puppeteer browsers install chrome
```

成功すると実行ファイルのパスが表示されます。

```text
chrome@150.0.7871.24
/home/<user>/.cache/puppeteer/chrome/linux-150.0.7871.24/chrome-linux64/chrome
```

### 4. 不足する共有ライブラリの確認とインストール

`ldd`で実行ファイルの依存ライブラリを確認します。

```bash
CHROME=/home/<user>/.cache/puppeteer/chrome/linux-150.0.7871.24/chrome-linux64/chrome
ldd "$CHROME" | grep "not found"
```

```text
libnspr4.so => not found
libnss3.so => not found
libnssutil3.so => not found
libsmime3.so => not found
libasound.so.2 => not found
```

これらはUbuntuの`libnss3`と`libasound2`パッケージに含まれています（sudoが必要な唯一のステップです）。

```bash
sudo apt update
sudo apt install -y libnss3 libasound2
```

### 5. VS Code拡張機能にChromeの場所を教える

`Markdown PDF`拡張機能の設定`markdown-pdf.executablePath`に、手順3で取得したパスを指定します。`settings.json`に以下を追加します。

```json
{
  "markdown-pdf.executablePath": "/home/<user>/.cache/puppeteer/chrome/linux-150.0.7871.24/chrome-linux64/chrome"
}
```

設定後、`Developer: Reload Window`でVS Codeを再読み込みすれば反映されます。

## 使い方

1. PDF化したいMarkdownファイルを開く
2. コマンドパレット（`Ctrl+Shift+P`）→ `Markdown PDF: Export (pdf)`
3. 同じフォルダに同名の`.pdf`が生成される

## おまけ: mermaid記法もそのままPDF化できる

`Markdown PDF`拡張機能は、\`\`\`mermaid コードブロックを自動でmermaid.js（デフォルトはunpkg.com経由のCDN）で描画してからPDF化してくれます。追加設定なしで以下のように書くだけです。

````markdown
```mermaid
graph TD
    A[開始] --> B{条件分岐}
    B -->|Yes| C[処理A]
    B -->|No| D[処理B]
    C --> E[終了]
    D --> E
```
````

PDF出力時にネットワーク経由でmermaid.jsを読み込むため、オフライン環境では使えない点に注意してください。

## まとめ

WSL環境で`Markdown PDF`拡張機能を動かすには、以下が揃っている必要があります。

- Chrome/Chromium本体（`npx puppeteer browsers install chrome`でsudo無しで取得可能）
- zip展開手段（`unzip`または`yauzl`）
- 共有ライブラリ（`libnss3`, `libasound2`など。ここだけsudoが必要）
- 拡張機能への実行パス指定（`markdown-pdf.executablePath`）

一つずつエラーメッセージを潰していけば、追加のシステム変更を最小限にしてPDF出力環境を作れます。mermaid記法もそのまま使えるので、図解入りのドキュメントも手軽にPDF化できます。

## 参考リンク

- [Markdown PDF - VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=yzane.markdown-pdf)
- [Puppeteer Troubleshooting](https://pptr.dev/troubleshooting)
- [@puppeteer/browsers - npm](https://www.npmjs.com/package/@puppeteer/browsers)
