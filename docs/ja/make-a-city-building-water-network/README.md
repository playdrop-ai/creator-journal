# 貯水池と三軒の家：配管を外したとき、止まる家だけを表示する

PlayDropチーム

外した配管の隣の家だけを断水にすると、先にある家の状態を取り違えます。変更のたびに貯水池から到達できるかを調べ直す設計を、分岐する配管で確かめます。

## 用意するもの

6×6のマス目に、貯水池R、分岐点J、家A、B、Cを置きます。配管はR-J、J-A、J-B、J-Cの4本です。隣り合う2マスをタップすると配管が1本置かれ、Rまで配管がつながる家だけを青、そうでない家を灰色にします。配管を1本選んで外すボタンも付けます。

## 試す手順

1. 4本をつないで、3軒とも青になることを確かめる。
2. R-Jを外して、A、B、Cが灰色になり、その名前が一覧に出るかを見る。
3. R-Jを戻し、J-Bだけを外して、Bだけが灰色になるかを見る。

## うまくいったか確かめる

R-Jを外すとA、B、Cの3軒、J-Bを外すとBだけが灰色になれば合格です。行き止まりの配管の隣で家が青のままなら、外した配管の周辺ではなく、変更のたびにRから到達判定をやり直します。

## 設定を一つだけ変えてみる

RとAを直接つなぐ配管を足して、R-Jを外してもAだけが青のままかを確認します。迂回路があると、距離ではなく経路の有無で決まることを確かめられます。

[関連するPlayDropチュートリアル](https://www.playdrop.ai/ja/create/learn/make-a-city-building-water-network) · [遊べる作例を開く](https://www.playdrop.ai/create/exercises/make-a-city-building-water-network.html#lang=ja)

[056-make-a-city-building-water-network.png](056-make-a-city-building-water-network.png)
