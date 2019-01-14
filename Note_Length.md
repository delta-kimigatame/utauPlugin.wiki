# Note
## Length関連


#### `void InitLength(string length)`
#### `void InitLength(int length)`
ノート長を初期化します．

***
#### `void SetLength(string length)`
#### `void SetLength(int length)`
ノート長を変更します．
変更したノート長はUtauPlugin.Output()で出力されます．

***
#### `int GetLength()`
ノート長を返します．
値が定義されていない場合，初期値480を返します．

***
#### `Boolean LengthIsChanged()`
ノート長が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse