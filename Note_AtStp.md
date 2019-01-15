# Note
## AtStp関連


#### `void InitAtStp(string atStp)`
#### `void InitAtStp(float atStp)`
@stpointを初期化します．

***
#### `void SetAtStp(string atStp)`
#### `void SetAtStp(float atStp)`
@stpointを変更します．
変更した@stpointはUtauPlugin.Output()で出力されます．

***
#### `float GetAtStp()`
@stpointを返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean AtStpIsChanged()`
@stpointが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasAtStp()`
@stpointがInitされていればture,されていなければfalseを返します．