# Note
## NoteNum関連


#### `void InitNoteNum(string noteNum)`
#### `void InitNoteNum(int noteNum)`
音高を初期化します．

***
#### `void SetNoteNum(string noteNum)`
#### `void SetNoteNum(int noteNum)`
音高を変更します．
変更した音高はUtauPlugin.Output()で出力されます．

***
#### `int GetNoteNum()`
音高を返します．
値が定義されていない場合，初期値60を返します．

***
#### `string GetNoteNumName()`
音高名を返します．
値が定義されていない場合，初期値"C4"を返します．

***
#### `string GetKey()`
音名を返します．
値が定義されていない場合，初期値"C"を返します．

***
#### `Boolean NoteNumIsChanged()`
音高が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse