# Note
## AtAlias関連

#### `void InitAtAlias(string atAlias)`
@aliasを初期化します．

***
#### `void SetAtAlias(string atAlias)`
@aliasを変更します．

***
#### `string GetAtAlias()`
@aliasを返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean AtAliasIsChanged()`
@aliasが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasAtAlias()`
@aliasがInitされていればture,されていなければfalseを返します．