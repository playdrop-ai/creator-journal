# AIで作ったパズルを公開前に確かめる：リセット、クリア、無効な手のテスト

PlayDropチーム

「うまく動く」という書き方では合否が決まりません。目で見える結果を1つずつ書いたテストを3つ作り、遊べるビルドで試して、あいまいな指示をプロンプトに戻します。

## 用意するもの

3×3のスライドパズルに、リセットボタン、勝利メッセージ、テストのメモ欄を用意します。開始配置は「1 2 3 / 4 _ 6 / 7 5 8」です。5を上へ、8を左へ動かすと、完成形「1 2 3 / 4 5 6 / 7 8 _」になります。

## 試す手順

1. 3つのテストを書く。リセットで開始配置に戻る、完成形で勝利が出る、空きと隣り合わない左上の1を押しても盤面が変わらない。
2. 遊べるビルドで各テストを試し、合格か不合格かと、見えたものを書く。
3. リセットで手数も0に戻るのかなど、あいまいな点を探し、狙う動作を1文でプロンプトに足す。

## うまくいったか確かめる

各テストが見える結果1つで書かれ、記録に見たものが残っていれば合格です。再現しない結果には、正確な手順を足します。「うまく動く」と書いたテストは、「5を押すと5が空きのマスへ動く」のように直します。症状だけのメモには、期待する動作も書き足します。

## 設定を一つだけ変えてみる

手数カウンタを足し、無効な手のときにカウンタが増えないというテストを追加します。増えるなら、その動作をプロンプトに足して再生成し、同じ3つのテストをもう一度流します。

[関連するPlayDropチュートリアル](https://www.playdrop.ai/ja/create/learn/write-acceptance-tests-for-an-ai-made-puzzle) · [遊べる作例を開く](https://www.playdrop.ai/create/exercises/write-acceptance-tests-for-an-ai-made-puzzle.html#lang=ja)

[104-write-acceptance-tests-for-an-ai-made-puzzle.mp4](104-write-acceptance-tests-for-an-ai-made-puzzle.mp4)
[104-write-acceptance-tests-for-an-ai-made-puzzle.vtt](104-write-acceptance-tests-for-an-ai-made-puzzle.vtt)
