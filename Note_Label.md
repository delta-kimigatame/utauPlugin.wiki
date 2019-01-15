# Note
## Label関連

#### `void InitLabel(string label)`
ラベルを初期化します．

***
#### `void SetLabel(string label)`
ラベルを変更します．

***
#### `string GetLabel()`
ラベルを返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean LabelIsChanged()`
ラベルが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasLabel()`
ラベルがInitされていればture,されていなければfalseを返します．