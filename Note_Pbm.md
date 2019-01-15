# Note
## Pbm関連


#### `void InitPbm(string pbm)`
PBMを初期化します．

","区切りの文字列を受け付けます．


***
#### `void SetPbm(string pbm, int point)`
PBMを変更します．
変更したPBMはUtauPlugin.Output()で出力されます．

***
#### `List<string> GetPbm()`
PBMを返します．
値が定義されていない場合，空のリストを返します．

***
#### `Boolean PbmIsChanged()`
PBMが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse