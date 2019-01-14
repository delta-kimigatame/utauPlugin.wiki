# VoiceBank
`namespace UtauVoiceBank`

prefix.mapのデータを保持します．

***
#### `VoiceBank()`
#### `VoiceBank(string DirPath)`
初期化．


|変数名|説明|
|:------------------|:-----------------------------------|
|`String DirPath`|音源ルートへのフルパス|
|`Dictionary<string,Oto> oto`|原音設定辞書|
|`Dictionary<string, MapValue> prefixMap`|prefix.map辞書|
|`Dictionary<string, Dictionary<string, MapValue>> prefixMaps`|prefix.map辞書(multi-prefix.map用)|
***

#### `void InputPrefixMap()`
dirPathのルートにあるprefix.mapを`Dictionary <string, MapValue> prefixMap`に格納します．

keyは`Note.GetNoteNumName()`で取得できる音高名です．
***

#### `void InputPrefixMapAll()`
`Dictionary <string, Dictionary <string, MapValue>> prefixMaps`にprefix.mapを格納します．

dirPathのルートは`prefixMaps[""]`に， サブフォルダのprefix.mapが`prefixMaps["dirName"]`に格納されます．

2019年1月14日現在UTAU本体でサポートされておりませんが，開発者のtwitterから予想される次期アップデート仕様です．
***
#### `void InputOto()`
dirPathのルートにあるoto.iniを`Dictionary <string, Oto> oto`に格納します．

keyは原音設定のエイリアスとファイル名が設定されます．

同一のキーがある場合先に読み込まれた内容が適用されます．

***
#### `void InputOtoAll()`

dirPath以下サブフォルダ内のoto.iniを`Dictionary <string, Oto> oto`に格納します．

標準ではdirPathの子フォルダまでですが，Recursive=trueとすると，再帰的に子フォルダからoto.iniを探します．

2019年1月14日現在UTAU本体では再帰的なoto.iniの検索はサポートされていおりませんが，開発者のtwitterから予想される次期アップデート仕様です．