# AI製クイズを翻訳しても答えが漏れないようにする：識別子で判定し、二言語で解く

PlayDropチーム

翻訳するとヒントが答えそのものになったり、逆に何も絞れなくなったりします。正解を位置や表示文ではなく識別子で持ち、両言語で全問を解き直します。

## 用意するもの

オリジナルの島に関する8問を作り、各問に4つの答えボタンを付けます。正解は問題番号ごとの識別子（例：q03はisland_coral）で保存します。日本語と英語の切り替えを付け、ヒント文は両言語で書きます。表示幅は360ピクセルで確認します。

## 試す手順

1. 各問で選択肢の並びを3回入れ替えて、正解の判定が変わらないことを確かめる。
2. 言語を切り替え、360ピクセル幅で最も長い選択肢が切れないかを見る。
3. 両言語で8問すべてに正解を選び、ヒントが正解の選択肢の文字列をそのまま含んでいないかを読む。

## うまくいったか確かめる

並びを変えても同じ識別子で採点され、切れる選択肢がなく、両言語で8問に正解できれば合格です。切れるなら、ボタンを2行に折り返します。翻訳したヒントが正解の文字列を含むなら、性質を表す言い方に書き直します。

## 設定を一つだけ変えてみる

「名前が5文字」のように文字数に頼るヒントを1問足して、両言語で絞り込みが変わるかを確かめます。変わるなら、文字数に依存しない手がかりに差し替えます。

[関連するPlayDropチュートリアル](https://www.playdrop.ai/ja/create/learn/translate-an-ai-made-quiz-without-revealing-answers) · [遊べる作例を開く](https://www.playdrop.ai/create/exercises/translate-an-ai-made-quiz-without-revealing-answers.html#lang=ja)

[082-translate-an-ai-made-quiz-without-revealing-answers.png](082-translate-an-ai-made-quiz-without-revealing-answers.png)
