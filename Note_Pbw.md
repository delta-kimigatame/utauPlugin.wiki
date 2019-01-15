# Note
## Pbw関連


#### `void InitPbw(string pbw)`
PBWを初期化します．

","区切りの文字列を受け付けます．

***
#### `void SetPbw(string pbw, int point)`
#### `void SetPbw(int pbw, int point)`
#### `void SetPbw(float pbw, int point)`
PBWを変更します．
変更したPBWはUtauPlugin.Output()で出力されます．

***
#### `List<float> GetPbw()`
PBWを返します．
値が定義されていない場合，初期値"-25"を返します．

***
#### `Boolean PbwIsChanged()`
PBWが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse