# Note
## Velocity関連


#### `void InitVelocity(string velocity)`
#### `void InitVelocity(int velocity)`
子音速度を初期化します．

***
#### `void SetVelocity(string velocity)`
#### `void SetVelocity(int velocity)`
子音速度を変更します．
変更した子音速度はUtauPlugin.Output()で出力されます．

***
#### `int GetVelocity()`
子音速度を返します．
値が定義されていない場合，初期値100を返します．

***
#### `Boolean VelocityIsChanged()`
子音速度が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasVelocity()`
子音速度がInitされていればture,されていなければfalseを返します．