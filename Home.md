# GBメモリカートリッジに書き込みたい

## 資材
- Ardiuno Mega 2560 R3 (互換ボード)
- カートリッジコネクタ
  - ジャンク品から拝借
  - 2018/02現在，入手性がよさそうなのは64GBパック，DS，DS Lite

## 経過
- ROMをdumpできるところまでは辿り着いた
- GBメモリをdumpしてみたところ0x4000-0x7fffと0x8000-0xbfffが同じ
  - バンク切り替えに失敗してる？
  - /RST (カートリッジのpin30) にVCCを10kΩのプルアップ抵抗経由で印加(GBCartReadと同様)するとうまくいった
  - INPUT_PULLに設定したピンと接続(cartreaderと同様)だとNGっぽい
  - [Game boy pak reader and the cartridge header.](https://dragaosemchama.com/en/2015/12/gameboy-pak-reader-cartridge-header/)
    - *Miraculously, some cartridges still worked while this was low, leading me to believe the problem was something else.*
  - /RSTがHIGHになってないとレジスタ書き込み全般が失敗するみたい

- ROMに書き込みできるようになったが，気付いたら<del>SRAMに書き込めなくなってた</del>SRAMの読み込みに失敗してた
  - RAM読み込み時に/CSをLOWにしていなかった

- MBC2のRAMの先頭1バイトがうまく書けてないっぽい(0b0001を書きたいのに読むと0b0000になってる)
- MBC5でRAMの0x6000(bank3:0xA000)が0x00になる
  - 書き込み時，アドレスのMSBが1のときだけ/CSをLOWにするようにしたら改善した
  - 最後にRAMをdisableするときに0x0000へ書き込む0x00がRAMに書かれてしまっていた？

- MBC5のROM(LSDj)を書き込んだGBメモリでRAMに書き込んだ後読み込むと最後のバンクの内容が先頭から繰り返し書かれている
  - バンク切り替えができていない？
  - 読むのに失敗しているか，書くのに失敗しているか
  - SRAMは1024kbits(128kbytes)，64kbits(8kbytes)×16ブロック
  - [nesdev.com • View topic - How to program a NINTENDO POWER Cartridge ?](https://forums.nesdev.com/viewtopic.php?f=12&t=11453&start=139)によると32kbytes(4ブロック)が最大？
    - [ニンテンドウパワーのゲームタイトル一覧 - Wikipedia](https://ja.wikipedia.org/wiki/%E3%83%8B%E3%83%B3%E3%83%86%E3%83%B3%E3%83%89%E3%82%A6%E3%83%91%E3%83%AF%E3%83%BC%E3%81%AE%E3%82%B2%E3%83%BC%E3%83%A0%E3%82%BF%E3%82%A4%E3%83%88%E3%83%AB%E4%B8%80%E8%A6%A7#%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%9C%E3%83%BC%E3%82%A4)を見てもB×4が最大
  - [GB Memory Binary Maker](https://github.com/Infinest/GB-Memory-Binary-Maker)で作成したmapファイルではB5 00 00 (MBC5, ROM 1Mbytes, RAM 8kbytes) となっていた
  - B5 80 00 (MBC5, ROM 1Mbytes, RAM 32kbytes) に変えてみる
    - LSDjは起動したがSAVE/LOADが無い(該当メニューがRESET MEMORYになってる)
  - B7 80 00 にしても変化なし

- アドレス0x0000のデータばっかり読める
  - /RDをLOWにし忘れてる

- GBメモリのWakeupに失敗する
  - /RSTが外れてた

## LSDjを動かす場合
- 前述のとおりSRAMサイズが足りないがSAVE/LOAD(作業中の曲データの退避/復帰)ができない以外は動作する様子
- セーブデータをPCとの間で読み書きする場合，writeboyはROMヘッダのとおり128kbytesを読み書きしようとする
  - カートリッジからの読み出しは問題ないが，エミュレータ等で作成した本来の128kbytes分のSRAMイメージを書き込むと正常に動作せずセーブデータが初期化されてしまう
  - おそらく32kbytes分の領域に繰り返し書き込んでしまっている
  - とりあえずセーブデータの最初の32kbytes×4のsavファイルを作って書き込むといいかも


## 参考

### ハードウェア

#### カートリッジコネクタ部

- [そうだGB Cart Flasher を作ろう : synthgeek](http://synthgeek.exblog.jp/19954318/)
- [チップチューンへの道！～第4回 GB CART FLASHERの制作～ – すいラボ](https://sui-lab.info/archives/1210)
- <del>[rdoz.blog - ゲームボーイ・ロム吸い出し #1](http://rdoz.net/2/231/)</del>

#### Arduinoとの接続

- [こーどねーむ「ホンコン」 with Arduino を作る - GBAプログラミング跡地](http://akkera102.hatenablog.com/entry/2017/01/19/145234)
  - Arduino Megaを使うことで<del>シフトレジスタ</del>ICを省略
- [こーどねーむ「ホンコン」 with Arduino](http://susumutaniyama.github.io/HongKongArduino/)
  - 上のオリジナル版
- [Arduino - PinMapping2560](https://www.arduino.cc/en/Hacking/PinMapping2560)

### ソフトウェア

- [GitHub - sanni/cartreader: An Arduino based cartridge reader for video game systems](https://github.com/sanni/cartreader)
  - *Reads and writes Nintendo Power Game Boy Memory Flash Cartridges* とある
- [GBCartRead – Gameboy Cart Reader « insideGadgets](https://www.insidegadgets.com/projects/gbcartread-gameboy-cart-reader/)
  - [GBCartRead: Arduino based Gameboy Cart Reader – Part 1: Read the ROM « insideGadgets](https://www.insidegadgets.com/2011/03/19/gbcartread-arduino-based-gameboy-cart-reader-%E2%80%93-part-1-read-the-rom/)
  - [GitHub - insidegadgets/GBCartRead: Read ROM, Read RAM or Write RAM from/to a Gameboy Cartridge. (License CC-BY)](https://github.com/insidegadgets/GBCartRead)
- [Arduinoを使ったgameboyカードリッジのdump](https://www.slideshare.net/__106__/arduinogameboydump)
  - [GitHub - 106-/gbdumper: Arduinoを使ってゲームボーイのROMを吸い出す](https://github.com/106-/gbdumper)

### GB本体/GBカートリッジ仕様

- [Foreword \- Pan Docs](https://gbdev.io/pandocs/)
  - [MBCs \- Pan Docs](https://gbdev.io/pandocs/MBCs.html)
- [ＧＢシリアルリーダー](http://kaele.com/~kashima/games/gbread2.html)
  - GBのメモリーアクセスタイミング
- [h3nnn4n/gameboy_documentation: This is a repository containing a backup and a list of several documentation that I found on the Internet while developing my gameboy emulator.](https://github.com/h3nnn4n/gameboy_documentation)
- [Emulating a GameBoy Cartridge with an STM32F4. Part 1 · Dhole's blog](https://dhole.github.io/post/gameboy_cartridge_emu_1/)
- [avivace/awesome-gbdev: A curated list of Game Boy development resources such as tools, docs, emulators, related projects and open-source ROMs.](https://github.com/avivace/awesome-gbdev)

### GBメモリカートリッジ

- [How to program a NINTENDO POWER Cartridge ? \- Page 2 \- nesdev\.org](https://forums.nesdev.org/viewtopic.php?f=12&t=11453&start=15)
- [Gameboy Genius » Blog Archive » Gameboy project week 8: The white Nintendo Power official flash cartridge, a tale of reverse engineering, sweat and tears](http://blog.gg8.se/wordpress/2013/02/25/gameboy-project-week-8-the-white-nintendo-power-official-flash-cartridge-a-tale-of-reverse-engineering-sweat-and-tears/)
- [GitHub \- Infinest/GB\-Memory\-Binary\-Maker: An application to quickly generate binaries to burn to the official Nintendo GB Memory flash cartridge](https://github.com/Infinest/GB-Memory-Binary-Maker)
- [GB Memory - The Cutting Room Floor](https://tcrf.net/GB_Memory)
