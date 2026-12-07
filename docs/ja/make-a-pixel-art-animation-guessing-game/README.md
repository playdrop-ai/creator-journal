# 4コマのシルエットクイズ：スマホ幅で形の違いが見分けられるか

PlayDropチーム

シルエットは形がすべてなので、小さく表示すると細部がつぶれます。16×16のコマを整数倍で拡大し、スマホくらいの幅でも違いが分かるかを確かめます。

## 用意するもの

16×16ピクセルの暗い一色のシルエットを4コマ描きます。表示は4倍の64ピクセルで、image-rendering: pixelatedを指定し、画面幅は360ピクセルにします。「見せる」ボタンを押すたびに1コマずつ増やし、答えボタンは3つです。

## 試す手順

1. 4つのコマが見た目で違うことを確かめる。同じなら、手足を2ピクセルずらす。
2. 「見せる」を4回押して、全コマが順に並ぶことと、5回目が押せないことを確かめる。
3. 2つ目のシルエットを足して360ピクセル幅で見比べ、正解のボタンを押して、答えのメッセージが1回だけ出ることを確かめる。

## うまくいったか確かめる

4回目で4コマが順に並び、5回目は効かず、メッセージが1回だけなら合格です。4コマ×64ピクセルと余白は360ピクセルに収まります。しっぽなどの細部がぼやけるなら、形を単純にします。拡大が整数倍でないと、ぼやけやすくなります。

## 設定を一つだけ変えてみる

表示を3倍の48ピクセルにして、どの細部が先に区別できなくなるかを見ます。見分けに必要な最小の太さを、ピクセル数で決めます。

[関連するPlayDropチュートリアル](https://www.playdrop.ai/ja/create/learn/make-a-pixel-art-animation-guessing-game) · [遊べる作例を開く](https://www.playdrop.ai/create/exercises/make-a-pixel-art-animation-guessing-game.html#lang=ja)

[103-make-a-pixel-art-animation-guessing-game.mp4](103-make-a-pixel-art-animation-guessing-game.mp4)
[103-make-a-pixel-art-animation-guessing-game.vtt](103-make-a-pixel-art-animation-guessing-game.vtt)
