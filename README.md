# PoE2-Jp-Translator-Bookmarklet
- このブックマークレットはPoE2向けの英語Webサイトのスキルジェムやパッシブスキルを単語単位でPoE2用語にて日本語化するブックマークレットです。
- 全文翻訳ではなく、固有名詞部の翻訳のみになります。
 
# PoE2 対応状況
- PoE2 バージョン： 1.0.1

# 辞書対応状況・更新履歴
- 2026/12/29 - 辞書をPoE2 1.0.1向けにアップデート
- 2026/12/17 - 辞書をPoE2 1.0.0向けにアップデート
- 2026/06/17 - Unique Item に仮対応（関係ないデータが多く、少し重いかも）
- 2026/06/17 - Support Gem に対応
- 2026/06/16 - Active Skill に対応
- 2026/06/16 - Passive Skill に対応

# Bookmarklet動作確認済みWebページ
- https://mobalytics.gg/poe-2
- https://maxroll.gg/poe2
- https://poe.ninja/poe2 ※poe.ninjaは26/12/17現在、サイト側で日本語表示に対応しています。

# 使用イメージ
<img src="./img/demo_mobalytics.png" width="450">
<img src="./img/demo_ninja1.png" width="450">
<img src="./img/demo_ninja2.png" width="450">


# 使用方法
- ※詳細は後で書く （bookmarklet.jsをブックマークに保存する。）
1. ブックマークを右クリック
2. ページを追加...
3. 名前は適当にJpTran等
4. 以下をスクリプトをURLに貼付して保存
- [Bookmarklet](https://raw.githubusercontent.com/ReHideAway/PoE2-Jp-Translator-Bookmarklet/refs/heads/main/bookmarklet.js)
- かなり長いですが、そのまま貼り付けてください。
6. 単語変換したいWebページで先ほど作ったブックマークを押す

# 辞書一覧
[gist.github.com/ReHideAway](https://gist.github.com/ReHideAway)
| ファイル名 | 概要 |
| -- | -- |
| index.json | 目次ファイル |
| passiveskills.json | パッシブスキル辞書 |
| unique.json | ユニークアイテム辞書 |
| baseitemtypes.json | スキルジェム・装備・カレンシー辞書 |


# 注意点
- 辞書が変更されてもブラウザのキャッシュの影響ですぐに更新されない可能性があります。
- 同じ英語で違う和訳がある場合（SkillgemとPassiveで同じ単語など）、/（スラッシュ）区切りで2個表示されます。
- 例：Whirling Assalt → ワーリングアサルト/旋風攻撃

# 動作原理
- 複数の辞書があり、それらを呼んでJavaScriptにて書き換えています。
- [index.json](https://gist.github.com/ReHideAway/5b5d0b6d6db335003ef83514cbdfe373) に辞書一覧が登録されています。
- 各辞書の内容はindex.jsonから辿れば見れます。

# 辞書の変更方法
- ※詳細は後で書く
- 特定の辞書のみにしたり、自作辞書を追加など
- github gistでindex.jsonで読み込む辞書を登録しているので、自分で準備すれば変更可能


