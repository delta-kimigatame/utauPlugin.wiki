# Welcome to the utauPlugin wiki!

* 飴屋／菖蒲氏によって公開されている，Windows向けに作成された歌声合成ソフトウェア「UTAU」の， 
プラグイン作成のためのC#クラスライブラリです． 
* Visual studio(.Net Framework 4.5)での使用を想定しています．
* UTAU公式サイト(http://utau2008.web.fc2.com/) 
* UTAUプラグインの仕様(https://www20.atwiki.jp/utaou/pages/64.html)
* 多分外国の2バイト環境でも動きます． 本家がutf-8になりそうなので，当面様子見の予定です．

# 目次
1. [導入方法](Install)
2. [使い方](Tutorial)
3. APIリファレンス
   1. utauPlugin
      1. [UtauPlugin](UtauPlugin)
         1. [EntryMethods](EntryMethod)
      2. Ust
      3. Note
         1. Entry
         2. Pre
         3. Mode2Pitch
         4. Envelope
         5. Vibrato
         6. Alias
   2. UtauVoiceBank
      1. UtauVoiceBank
      2. MapValue
      3. Oto
   3. Wave
      1. Wave