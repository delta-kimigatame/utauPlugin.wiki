# Note
## Pbs関連


#### `void InitPbs(string pbs)`
PBSを初期化します．

受け付けるpbsの書式は
* pbsTime;pbsHeight
* pbsTime,pbsHeight
* pbsTime

のいずれかです．
pbsTime/pbsHeightがそれぞれ""だった場合0で初期化します．

***
#### `void SetPbs(string pbs)`
PBSを変更します．
変更したPBSはUtauPlugin.Output()で出力されます．

***
#### `string GetPbs()`
PBSを返します．
値が定義されていない場合，初期値"-25"を返します．

***
#### `float GetPbsTime()`
PBSの時間要素を返します．
値が定義されていない場合，初期値-25fを返します．

***
#### `float GetPbsHeight()`
PBSの音高要素を返します．
値が定義されていない場合，初期値0fを返します．

***
#### `Boolean PbsIsChanged()`
PBSが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse