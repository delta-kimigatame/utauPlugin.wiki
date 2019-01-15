# Note
## Pitches関連

#### `void InitPitches(string pitches)`
mode1のピッチ数列を初期化します．

pitchesは","区切りの文字列で通常5tickに1つ与えられます．

***
#### `void SetPitches(string pitches)`
#### `void SetPitches(List<int> pitches)`
mode1のピッチ数列を変更します．

***
#### `List<int> GetPitches()`
mode1のピッチ数列を返します．
値が定義されていない場合，初期値として空のリストを返します．

***
#### `Boolean PitchesIsChanged()`
mode1のピッチ数列が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasPitches()`
mode1のピッチ数列がInitされていればture,されていなければfalseを返します．