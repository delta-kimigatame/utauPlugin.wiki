# Note
## AtPre関連


#### `void InitAtPre(string atPre)`
#### `void InitAtPre(float atPre)`
@preutterを初期化します．

***
#### `void SetAtPre(string atPre)`
#### `void SetAtPre(float atPre)`
@preutterを変更します．
変更した@preutterはUtauPlugin.Output()で出力されます．

***
#### `float GetAtPre()`
@preutterを返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean AtPreIsChanged()`
@preutterが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasAtPre()`
@preutterがInitされていればture,されていなければfalseを返します．