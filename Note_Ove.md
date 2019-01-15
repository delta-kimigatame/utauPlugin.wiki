# Note
## Ove関連


#### `void InitOve(string ove)`
#### `void InitOve(float ove)`
オーバーラップを初期化します．

***
#### `void SetOve(string ove)`
#### `void SetOve(float ove)`
オーバーラップを変更します．
変更したオーバーラップはUtauPlugin.Output()で出力されます．

***
#### `float GetOve()`
オーバーラップを返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean OveIsChanged()`
オーバーラップが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasOve()`
オーバーラップがInitされていればture,されていなければfalseを返します．