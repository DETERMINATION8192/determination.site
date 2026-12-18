+++
date = '2026-12-12T00:35:36+09:00'
publishDate = "2026-12-18T01:30:00+09:00"
title = "電通大で高校のChromebookを使い続けることはできるのか"
summary = "Chromebookを限界まで使い倒す"
categories = ["UEC"]
tags = ["Chromebook"]
+++
この記事は[UEC Advent Calendar 2026](https://adventar.org/calendars/12888) 17日目の記事です。

## はじめに

みなさんはChromebookを持っていますか?私は中学時代に学校で買わされました。

具体的には分かりませんが、私の一つ上ぐらいの世代からはGIGAスクール構想でChromebookあるいはそれに類するノートPCなどを買っている人がいると思います。

大学に進学すると新しいPCに買い替える人がほとんどだと思います。しかし、ノートPCは近年では高いです。新しく買うことなく、Chromebookを使い続けることができるのではないでしょうか。

今回は私がChromebookを大学生活で使って分かった、できることとできないことをまとめていきます。

## 前提条件

### スペック

| CPU | Intel® Celeron® Processor N4020 |
| --- | --- |
| メモリ | 4GB |
| ストレージ | eMMC 32GB |

### ChromeOSじゃない

私のChromebookはファームウェアを書き換えていて、ChromeOSではなく別のLinux系OSを入れています。もしChromeOSのまま大学で運用したいという人がいたらすみません、この記事は参考になりません。(はたしてそんな酔狂な人が存在するのでしょうか?)

## 普通にできること

まずは普通に動かせる物を挙げていきます。

- CUI環境でPythonなどのプログラミング言語を動かしたり、SSH接続したりする。\
  &emsp;さすがにできる。

- i3, swayなどの軽量なウィンドウマネージャのGUIを動かす \
  &emsp;ChromeOSにもデスクトップ環境はあるからね。

- Bluetooth, Wi-Fi\
  &emsp;まあChromeOSでもできますから。

- ブラウジング\
 &emsp;Chromebookだからブラウザぐらいは使えないとね。

- LibreOfficeを動かす\
  &emsp;ちょっと重いけど、実験の結果のグラフを作ることができた。

## 動くけどちょっと辛い

- Zoom\
&emsp;カメラ・マイクオフなら参加できるしクイズにも回答できる、が、それでも重かった。

- 軽めのゲームを動かす\
&emsp;ChromeOSのころはSteamの要件を満たしていなくて入れられなかったけどLinux入れてSteam入れたら意外と動いた、と思いきや遊んでる間にChromebookが爆熱を発してた。


## できない物

残念ながらChromebookではできなかったこと。

- 有線イヤホン (ChromeOSではできるのに!!)\
  &emsp;なんかChromebookのイヤホンジャックはファームウェア書き換えてLinux入れてるとうまく動かないらしい、詳細は忘れた。

- Discordのボイスチャット\
  &emsp;しばらく耐えたあとFirefoxのタブがクラッシュした。

- Unity\
  &emsp;Unityエディタのダウンロードまではできたけど、さすがに動かなかった。

- Windows11のインストール\
&emsp;必要ストレージ52GB、このChromebookのストレージは32GBなので無理です。 (Windows 10とかTiny 11なら一応入る)

- FreeBSDのインストール\
&emsp;[FreeBSDオタクの友人](https://ceesta.net/articles/freebsd-install/)にそそのかされてインストールしようとしたけどインストーラ起動しただけでカーネルパニックした。

- Haiku OSのインストール\
&emsp;Haikuオタクの友人にそそのかされてインストールしようとしたけどHaikuがeMMCのディスクを認識してくれなかった。

## まとめ

結論として、Chromebookで大学生活を送ることは可能です、実際に私は二週間ほどChromebookのみで生活していた時期がありました。

明らかに厳しいものを動かそうとしなければ、あと、微妙に処理が遅いのに耐える忍耐があれば案外なんでもできます。

コンピュータオタクの皆様におかれましては、いくらでも遊べる計算機としてChromebookを活用してみるのはいかがでしょうか。私は遊び道具だと思ってChromebookをいつも酷使しています。

ちなみにバッテリーに関してですが、日々の酷使によってバッテリーヘルスが70%まで減っているにも関わらず一日分の講義ぐらいなら持ちます、スペックが悪すぎて消費電力が少ないからですかね?..

## おわりに: ChromebookにLinuxを入れる方法

こんな記事を書いたのだからLinuxを入れる方法は説明しなければいけない気がするけど説明するの面倒だなあ。

と思っていたら、なんと[自作OS Advent Calendar 2026](https://adventar.org/calendars/13471)でこの記事と同日にhikaliumさんがChromebookにUEFIを焼く記事を書かれていました。この記事を見てChromebookにLinuxを入れたくなった方はぜひhikaliumさんの記事を見てUEFIを焼きましょう!(他人任せ)

[なんとかbookで安くてうまい！自作OSテスト環境構築のススメ - /var/log/hikalium](https://hikalium.hatenablog.jp/entry/2026/12/17/180618)
