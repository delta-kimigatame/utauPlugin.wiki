# Note
## Stp関連


#### `void InitStp(string stp)`
#### `void InitStp(float stp)`
stpを初期化します．

***
#### `void SetStp(string stp)`
#### `void SetStp(float stp)`
stpを変更します．
変更したstpはUtauPlugin.Output()で出力されます．

***
#### `float GetStp()`
stpを返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean StpIsChanged()`
stpが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse
***
#### `Boolean HasStp()`
stpがInitされていればture,されていなければfalseを返します．