# Note
## AtOve関連


#### `void InitAtOve(string atOve)`
#### `void InitAtOve(float atOve)`
@overlapを初期化します．

***
#### `void SetAtOve(string atOve)`
#### `void SetAtOve(float atOve)`
@overlapを変更します．
変更した@overlapはUtauPlugin.Output()で出力されます．

***
#### `float GetAtOve()`
@overlapを返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean AtOveIsChanged()`
@overlapが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasAtOve()`
@overlapがInitされていればture,されていなければfalseを返します．