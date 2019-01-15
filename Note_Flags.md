# Note
## Flags関連

#### `void InitFlags(string flags)`
フラグを初期化します．

***
#### `void SetFlags(string flags)`
フラグを変更します．

***
#### `string GetFlags()`
フラグを返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean FlagsIsChanged()`
フラグが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasFlags()`
フラグがInitされていればture,されていなければfalseを返します．