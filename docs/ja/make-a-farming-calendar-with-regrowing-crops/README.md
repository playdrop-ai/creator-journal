# 10ターンで比べる：一度きりの作物と再収穫できる作物

PlayDropチーム

収穫が早くても一度きりの作物は、再び実る作物に途中で追い抜かれることがあります。収穫日の表示を作りながら、どのターンで逆転するかを確かめます。

## 用意するもの

畑を2つ、ターンカウンタ、所持コインを用意します。作物Aは2ターンで実り、3コインで1回だけ収穫できます。作物Bは4ターンで実り、収穫すると2コインで、その後は2ターンごとに再び実ります。それぞれに「Next harvest: turn N」を表示します。

## 試す手順

1. ターン終了ボタンで、植え替えなしに10ターン進める。
2. Bを収穫した直後の表示が、毎回「収穫したターン+2」になっているか見る。
3. ターン4、6、10の時点で、AとBのコイン合計を書き留める。

## うまくいったか確かめる

Bはターン4、6、8、10に収穫されるので、ターン10でBは8コイン、Aは3コインになるはずです。ターン4の収穫後の表示はturn 6です。turn 5なら再成長の時間を無視し、turn 8なら2倍にしています。Bが二度と実らないなら、収穫後に削除せず、タイマーをリセットします。

## 設定を一つだけ変えてみる

累計はターン4でAが3、Bが2、ターン6でBが4になり逆転します。Bの売値を1に下げて、ターン10で初めてBが上回ることを確かめ、逆転するターンの動きを見ます。

[関連するPlayDropチュートリアル](https://www.playdrop.ai/ja/create/learn/make-a-farming-calendar-with-regrowing-crops) · [遊べる作例を開く](https://www.playdrop.ai/create/exercises/make-a-farming-calendar-with-regrowing-crops.html#lang=ja)

[047-make-a-farming-calendar-with-regrowing-crops.png](047-make-a-farming-calendar-with-regrowing-crops.png)
