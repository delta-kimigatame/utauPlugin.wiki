# Note.Pre
`namespace utauPlugin`

先行発声値を扱います．

必要な操作は全てNoteにメソッドが定義されているため，
通常はここに記載のあるメソッドを利用する必要はありません．
***
#### `Pre(string pre)`
#### `Pre(int pre)`
#### `Pre(float pre)`
初期化．
プラグインデータから""を渡される場合があるため，
その場合0で初期化し，hasValueをfalseにします．
***
#### `void Set(string pre)`
#### `void Set(int pre)`
#### `void Set(float pre)`
値を変更します．
hasValueはtrueにします．setで""を与えないでください．
***
#### `float Get()`
値を返します．
***
#### `Boolean IsChanged()`
一度でもSetすればtrue,そうでなければfalseを返します．
***
#### `Boolean HasValue()`
通常trueを返します．ただし，""でInitされた場合falseを返します．