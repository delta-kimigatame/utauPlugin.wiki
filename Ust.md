# Ust
`namespace utauPlugin`

UST/UTAUプラグインデータの各種データを保持します．

***
#### `Ust()`
#### `Ust(string filePath)`
初期化．


|変数名|説明|
|:------------------|:-----------------------------------|
|`String FilePath`|tempファイルのフルパス|
|`float Version`|プラグインのバージョン|
|`String ProjectName`|プロジェクト名|
|`String VoiceDir`|音源ライブラリのフルパス|
|`String CacheDir`|キャッシュファイルのフルパス|
|`Float Tempo`|USTのテンポ|
|`String Tool1Path`|ツール1(append)のフルパス|
|`String Tool2Path`|ツール2(resamp)のフルパス|
|`String Flags`|UST全体のフラグ|
|`Boolean Mode2`|Mode2使用の有無|
|`Boolean utf8`|utf8形式かのチェック(現在使用していません)|
|`List<Note> Note`|各ノートの情報|