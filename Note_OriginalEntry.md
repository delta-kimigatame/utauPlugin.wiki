# Note
## 独自エントリ関連

UTAUは各プラグイン作者が独自エントリを定義することをサポートしています．

utauPluginでも以下のメソッドでサポートします．
***

#### `static void InitOriginalEntryDefault(string key,Object object)`
独自エントリを使用する場合，[UtauPlugin.Input](utauPlugin#Input)の前に使います．

エントリ名，Input時の動作，Output時の動作，エントリの初期値が登録されます．
***


#### `void InitOriginalEntry(string key, Object value)`
`key`という名前の独自エントリを初期化します．

***
#### `void SetOriginalEntry(string key, Object value)`
`key`という名前の独自エントリを変更します．

***
#### `Object GetOriginalEntry()`
`key`という名前の独自エントリを返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean OriginalEntryIsChanged()`
`key`という名前の独自エントリが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasOriginalEntry()`
`key`という名前の独自エントリがInitされていればture,されていなければfalseを返します．