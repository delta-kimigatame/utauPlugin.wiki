# Note
## AtFileName関連

#### `void InitAtFileName(string atFileName)`
@filenameを初期化します．

***
#### `void SetAtFileName(string atFileName)`
@filenameを変更します．

***
#### `string GetAtFileName()`
@filenameを返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean AtFileNameIsChanged()`
@filenameが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasAtFileName()`
@filenameがInitされていればture,されていなければfalseを返します．