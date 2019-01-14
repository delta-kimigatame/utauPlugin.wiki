# Note.NoteNum
`namespace utauPlugin`

ノートの音高情報を扱います．

必要な操作は全てNoteにメソッドが定義されているため，
通常はここに記載のあるメソッドを利用する必要はありません．

***
#### `NoteNum()`
#### `NoteNum(int num)`
#### `NoteNum(string num)`
初期化．
初期値がない場合60で初期化されます．

stringによる初期化は，音高名ではなく"60"などです．
***
#### `void Set(int num)`
#### `void Set(string num)`
音高を変更します．
保持している音高名もあわせて変更します．
***
#### `int Get()`
音高を返します．
***
#### `string GetName()`
音高名を返します．
***
#### `string GetKey()`
音名を返します．
***
#### `Boolean IsChanged()`
一度でもSetすればtrue,そうでなければfalseを返します．