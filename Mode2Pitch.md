# Note.Mode2Pitch
`namespace utauPlugin`

mode2の各エントリ(pbs,pby,pbm,pbw)を一括で扱います．
***
#### `Mode2Pitch()`
初期化．
***
#### `InitPbs(string pbs)`
pbsを初期化します．受け付けるpbsの書式は
* pbsTime;pbsHeight
* pbsTime,pbsHeight
* pbsTime

のいずれかです．
pbsTime/pbsHeightがそれぞれ""だった場合0で初期化します．
***
#### `void SetPbs(string pbs)`
pbs値を変更します．
変更の処理はInitPbsと同様です．
***
#### `string GetPbs()`
`pbsTime.ToString() + ";" + pbsHeight.ToString()`を返します．
ただし，pbsHeightが0の場合，`pbsTime.ToString()`を返します．
***
#### `Boolean PbsIsChanged()`
一度でもSetPbsすればtrue,そうでなければfalseを返します．
***
#### `InitPbw(string pbw)`
pbwを初期化します．受け付けるpbwの書式は
* pbsTime;pbsHeight
* pbsTime,pbsHeight
* pbsTime