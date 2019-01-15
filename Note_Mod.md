# Note
## Mod関連


#### `void InitMod(string mod)`
#### `void InitMod(int mod)`
モジュレーションを初期化します．

***
#### `void SetMod(string mod)`
#### `void SetMod(int mod)`
モジュレーションを変更します．
変更したモジュレーションはUtauPlugin.Output()で出力されます．

***
#### `int GetMod()`
モジュレーションを返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean ModIsChanged()`
モジュレーションが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasMod()`
モジュレーションがInitされていればture,されていなければfalseを返します．