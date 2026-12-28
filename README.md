# myplaywrite

Export a page you have permission to capture with Playwright and Chromium. Read the extracted text in Markdown and compare it with a full-page screenshot.

Playwright と Chromium で、保存許可のあるページからテキストやリンクを抽出します。Markdown とページ全体のスクリーンショットを見比べられます。

![A fictional local HTML page exported as Markdown and PNG, with an optional PDF](export-flow.svg)

*Original illustration of a fictional local page / 架空のローカルページを使った説明図です。*

## Local quick start / ローカルで試す

Use Node.js 18+ and npm at the repository root. The first two commands install dependencies and Chromium. The test uses a temporary local page.

Node.js 18 以上と npm を用意し、リポジトリ直下で実行します。最初の2行はインストールのため通信します。テストでは一時的なローカルページを使います。

```sh
npm install
npx playwright install chromium
npm test
```

### Export your own example / 架空のページを書き出す

Save the following as a new file named `demo.html` in the repository root. リポジトリ直下に次の内容で `demo.html` を新規作成します。

```html
<!doctype html>
<title>Paper garden</title>
<h1>Paper garden</h1>
<p>Fold three tulips.</p>
```

Pass its local file URL explicitly. The command below uses a POSIX shell in a directory without special URL characters. macOS や Linux のシェルで、URL の特殊文字を含まないパスから実行します。

```sh
npm run muse -- "file://$PWD/demo.html" --out out/demo
```

> **Always supply the input.** Without a positional argument the script reads `urls.txt`. It does not automate sign-in. Page resources and embedded images can still trigger requests.
>
> **入力は必ず指定してください。** 省略すると既存の `urls.txt` を読み込みます。自動ログインは行いません。ページ内のリソースや画像の取得で通信が発生する場合があります。

## Inspect the output / 出力を確認する

Start in `out/demo/demo_html/`. この例のページ別出力先は `out/demo/demo_html/` です。

| File | Contents / 内容 |
| --- | --- |
| `content.md` | Extracted text, links and image references / 抽出したテキスト・リンク・画像参照 |
| `page.png` | Full-page screenshot / ページ全体の画像 |
| `page.pdf` | Optional print output / PDF 生成に成功した場合のみ |
| `images/`, `frame-*.html` | Retrieved images and frame HTML when available / 取得できた画像とフレームの HTML |

Check `out/demo/summary.json` for each input’s status or error. A successful run does not guarantee a PDF or every image. Review saved HTML, addresses and screenshots before sharing. Live sites were not tested for this guide.

入力ごとの状態やエラーは `out/demo/summary.json` で確認します。処理が成功しても PDF や一部の画像が欠ける場合があります。共有前に HTML、アドレス、画像の内容を確認してください。実サイトでの動作は今回未確認です。
