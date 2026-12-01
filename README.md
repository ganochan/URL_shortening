```markdown
# サーバーレス URL短縮ツール

GitHub Pages と静的JSONファイル（`urls.json`）のみを使った、サーバー・データベース不要のURL短縮システムです。

## 短縮URLの形式

ベースURLの末尾に `#` と登録したIDを付けてアクセスします。

```text
[https://ganochan.github.io/URL_shortening/#](https://ganochan.github.io/URL_shortening/#)<ID>

```

**使用例：**

* `https://ganochan.github.io/URL_shortening/#1`
* `https://ganochan.github.io/URL_shortening/#sale`

---

## 新しい短縮URLの追加・変更方法

1. リポジトリ内の **[urls.json](https://www.google.com/search?q=./urls.json)** を開きます。
2. 右上の鉛筆アイコン（Edit this file）をクリックして編集画面を開きます。
3. `"短縮ID": "元の長いURL"` の形式で追記します。

```json
{
  "1": "[https://www.google.com/](https://www.google.com/)",
  "sale": "[https://www.example.com/very/long/url](https://www.example.com/very/long/url)...",
  "new_id": "[https://example.com/new-page](https://example.com/new-page)"
}

```

> **記述時の注意**
> * 各行の末尾にはカンマ（`,`）をつけますが、**最後の行の末尾にはカンマをつけない**でください（JSONエラーになります）。
> * URLは必ず `http://` または `https://` から始めてください。
> 
> 

4. 右上の **Commit changes...** を押して保存します。
5. GitHub Pages の反映（1〜2分程度）が完了すると、新しい短縮URLが有効になります。

---

## ファイル構成

* `index.html` : URLの `#` 以降のIDを読み取り、`urls.json` を参照して自動リダイレクトする本体
* `urls.json` : 短縮IDとリダイレクト先URLの対応表
* `README.md` : 本ドキュメント（使い方・仕様メモ）
```

