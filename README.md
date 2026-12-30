# M2Office-crews

[M2Office](https://github.com/OESF/M2Office) で使えるクルーの、コミュニティの公開リポジトリです。

クルーは、M2Office の秘書が頼める専門の係です（台帳・受付簿・決まった手順の業務など）。ここに載っているクルーは、M2Office の管理者ページの「クルー」→「追加」→「コミュニティ」から入れられます（その M2Office がこのリポジトリを使っているときだけ）。

## 載っているクルー

一覧は [catalog.json](catalog.json) です。クルーのフォルダは [crews/](crews/) にあります。

- 運営（Mark Brain Labs.）が中身を読んでから載せます。ただし、**動きは保証しません**。入れるときは、作った人・ライセンス・使う道具を見て決めてください
- 下げたものは `catalog.json` の `withdrawn` に理由とともに残ります。入れている M2Office では、管理者に理由が届きます

## 出し方

2 つの道があります。どちらも、運営が読んでから載せます。

| 出し方 | 向いている人 |
|---|---|
| M2Office のクラウド版で、クルーのカードの「コミュニティに出す」を押す（秘書に「〇〇をほかの会社にも使ってもらいたい」と頼んでも同じ） | GitHub を使わない人。会社の情報は AI が除き、管理者が承認したときだけ運営に届きます |
| このリポジトリに Pull Request を出す | GitHub に慣れた人。[CONTRIBUTING.md](CONTRIBUTING.md) を読んでください |

## ライセンス

[Apache License 2.0](LICENSE)。クルーのフォルダごとに、`ROLE.md` の `license` にも書いてあります。

## 不具合・質問

クルーの不具合と取り下げの頼みは [Issues](https://github.com/OESF/M2Office-crews/issues) へ。M2Office 本体の不具合は [M2Office の Issues](https://github.com/OESF/M2Office/issues) へ。インジェクション（AI をだます書き方）など、悪いものが載っていると思ったときは、Issue に場所を書いてください。
