# 六角形盤面の落ち物パズル：細い隙間に入るピースと消去条件

PlayDropチーム

六角形の盤面では隣のマスが6方向あり、回転は60度刻みです。幅1マスの隙間にピースがどの向きで入るかを見て、四角い盤面との違いを確かめます。

## 用意するもの

幅7マスの六角形盤面に、3つのオリジナルピース（棒＝3マスの直線、曲がり、三角）を作ります。回転ボタンは60度刻みです。同じ色の4マスが接したら消え、上のピースが落ちます。盤面の一か所に、深さ3マスで幅1マスの隙間を作ります。

## 試す手順

1. 各ピースを6回回転させ、盤面の端でも外へはみ出さないか見る。
2. 同じ色の4マスが接する配置を作り、消えて上が落ちることを確かめる。
3. 棒を隙間の上から落とし、回転の向きごとに入るかどうかを書き留める。

## うまくいったか確かめる

棒は3つの向きのうち、隙間に沿った1つだけが入るなら、細い隙間が回転の判断を求めています。すべて入るなら隙間が広すぎ、どれも入らないなら回転の軸を見直します。消去が起きないなら、隣接6方向の判定を確認します。

## 設定を一つだけ変えてみる

消去条件を「同じ方向に5マスつながったら消える」に変え、棒の向きで消せる列が変わるかを確かめます。四角い盤面との違いを、隣接方向の数、回転の刻み、消去ルールの3点から2つ書き留めます。

[関連するPlayDropチュートリアル](https://www.playdrop.ai/ja/create/learn/falling-hex-piece-puzzle) · [遊べる作例を開く](https://www.playdrop.ai/create/exercises/falling-hex-piece-puzzle.html#lang=ja)

[107-falling-hex-piece-puzzle-01.png](107-falling-hex-piece-puzzle-01.png)
[107-falling-hex-piece-puzzle-02.png](107-falling-hex-piece-puzzle-02.png)
[107-falling-hex-piece-puzzle-03.png](107-falling-hex-piece-puzzle-03.png)
[107-falling-hex-piece-puzzle-04.png](107-falling-hex-piece-puzzle-04.png)
[107-falling-hex-piece-puzzle-05.png](107-falling-hex-piece-puzzle-05.png)
[107-falling-hex-piece-puzzle.mp4](107-falling-hex-piece-puzzle.mp4)
