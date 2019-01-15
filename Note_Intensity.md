# Note
## Intensity関連


#### `void InitIntensity(string intensity)`
#### `void InitIntensity(int intensity)`
音量を初期化します．

***
#### `void SetIntensity(string intensity)`
#### `void SetIntensity(int intensity)`
音量を変更します．
変更した音量はUtauPlugin.Output()で出力されます．

***
#### `int GetIntensity()`
音量を返します．
値が定義されていない場合，初期値100を返します．

***
#### `Boolean IntensityIsChanged()`
音量が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse
***
#### `Boolean HasIntensity()`
音量ががInitされていればture,されていなければfalseを返します．