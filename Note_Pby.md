# Note
## Pby関連


#### `void InitPby(string pby)`
PBYを初期化します．

","区切りの文字列を受け付けます．
","で区切った後の値が""の場合0として扱います．

***
#### `void SetPby(string pby, int point)`
#### `void SetPby(int pby, int point)`
#### `void SetPby(float pby, int point)`
PBYを変更します．
変更したPBYはUtauPlugin.Output()で出力されます．

***
#### `List<float> GetPby()`
PBYを返します．
値が定義されていない場合，空のリストを返します．

***
#### `Boolean PbyIsChanged()`
PBYが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse