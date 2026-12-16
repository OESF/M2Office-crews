# クルーを出す

このリポジトリに Pull Request でクルーを出すときの決まりです。M2Office のクラウド版から出すときは、この文書は要りません（画面の「コミュニティに出す」を使ってください）。

## 置き方

1. `crews/{名前}/` にクルーのフォルダを置きます。名前は英小文字・数字・ハイフンです
2. フォルダには `ROLE.md`（ロール）を必ず置きます。書き方は M2Office の [開発者マニュアル 第8章](https://github.com/OESF/M2Office/blob/main/docs/developer/08-package.md) と、クルー開発ガイドを見てください
3. `ROLE.md` の front matter に `license`（例: `Apache-2.0`）と `metadata.m2office-version` を書きます。アイコンは `metadata.m2office-icon` に M2Office の線のアイコンの名前で書けます
4. 業務ごとに評価のケース（`evals/`）を 1 件以上置きます
5. **`catalog.json` は書き換えません**。取り込んだあとに GitHub Actions が作り直します

手元で確かめるには、M2Office を手元に置いて次を動かします。

```bash
npm run ext:catalog -- ../M2Office-crews
```

## 載せられないもの

- プログラム（`scripts/` など、M2Office が取り込むときに除くファイル）を含むもの
- 会社・人・取引先の名前、連絡先などが残っているもの
- 医療の情報（患者・診療・処方）を扱うもの、お金を確定させるもの
- AI をだます書き方（前の指示を無視させる・隠した文・頼まれていないのに外へ送らせる）を含むもの
- 自分で書いていないもの、公開してよいか分からないもの

## 署名（DCO）

コミットには `Signed-off-by:` を付けてください（`git commit -s`）。[Developer Certificate of Origin](https://developercertificate.org/) に同意したことを示します。

## 運営が見ること

自動の確かめ（形・ID の重なり・プログラムが無いこと・ライセンス・評価のケース）が通ったうえで、運営が中身を読みます。インジェクションの印（見えない文字・HTML のコメント・長い Base64・外の URL・指示を覆す言い回し・社外へ送る道具）が出た箇所は必ず読みます。直してほしいところは Pull Request に書きます。
