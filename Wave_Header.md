# Wave.Header
`namespace Wave`

wavのデータのヘッダ情報を保持します．


***
#### `Header()`
初期化．


|変数名|説明|
|:------------------|:-----------------------------------|
|`String RiffHead`|固定文字列"RIFF"|
|`int FileSize`|ファイルサイズ|
|`String WavHead`|固定文字列"WAVE"|
|`String FormatChunk`|固定文字列"fmt "|
|`int FormatChunkSize`|フォーマット関連の定義データのサイズ|
|`int FormatChunkId`|圧縮フォーマットのID|
|`int Channel`|モノラルなら1，ステレオなら2|
|`int SampleRate`|サンプル周波数(Hz)|
|`int BytePerSec`|データの転送速度|
|`int BlockSize`|量子化ビット数|
|`int BitPerSample`|サンプルあたりのバイト数|
|`String DataChunk`|固定文字列"data"|
|`int DataChunkSize`|データ定義関連のデータサイズ|
