# Note
## Envelope関連


#### `void InitEnvelope()`
#### `void InitEnvelope(string envelope)`
エンベロープを初期化します．

引数がない場合，pもvも空のListを作成します．

stringが与えられた場合，","で区切って以下の通りSetします．
p1,p2,p3,v1,v2,v3,v4,(使わない),p4,p5,v5

ただし，","で分割後の値の数が7つに満たない場合，
pは0でvは100で初期化します．

p4,p5,v5については省略可能です．
***
#### `void SetEnvelope(string envelope)`
エンベロープを変更します．

個別のポルタメントを編集したい場合，[Note.envelope.SetP](Envelope#SetP)や[Note.Envelope.SetV](Envelope#SetV)を使ってください．

***
#### `string GetEnvelope()`
"p1,p2,p3,v1,v2,v3,v4,%,p4,p5,v5"という書式に結合して文字列を返します．

p4,p5,v5は存在しない場合省略されます．

p4,p5,v5がすべて存在しない場合"%"も省略されます．

値が定義されていない場合，初期値"0,5,35,0,100,100,0"を返します．

リストを取得したい場合[Note.envelope.GetP](Envelope#GetP)や[Note.envelope.GetV](Envelope#GetV)を使ってください．



***
#### `Boolean EnvelopeIsChanged()`
エンベロープが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasEnvelope()`
エンベロープがInitされていればture,されていなければfalseを返します．