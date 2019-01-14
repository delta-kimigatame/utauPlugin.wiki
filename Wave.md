# Wave
`namespace Wave`

wavのデータを解析します．

oto.iniの解析に必要な最小限のデータのみがサポートされています．

***
#### `Wave()`
#### `Wave(string filePath)`
初期化．


|変数名|説明|
|:------------------|:-----------------------------------|
|`String FilePath`|wavファイルのフルパス|
|`Wave.Header header`|wavのヘッダ情報|
|`int PlayTime`|再生時間(ms)|

#### `void Read()`
FilePathのwavファイルを解析し，ヘッダ情報を取得します．

#### `Wave.Header GetHeader()`
ヘッダ情報を返します．