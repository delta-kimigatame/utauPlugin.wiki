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
      2. [Ust](Ust)
      3. [Note](Note)
         1. [API早見表](Note_Simplified)
         2. [Entry](Entry)
         3. [NoteNum](NoteNum)
         4. [Pre](Pre)
         5. [Pitches](Pitches)
         6. [Mode2Pitch](Mode2Pitch)
         7. [Envelope](Envelope)
         8. [Vibrato](Vibrato)
         9. [AliasData](AliasData)
   2. UtauVoiceBank
      1. [VoiceBank](VoiceBank)
      2. [MapValue](MapValue)
      3. [Oto](Oto)
   3. Wave
      1. [Wave](Wave)
         1. [Header](Wave_Header)