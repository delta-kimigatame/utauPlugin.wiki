# Note.Pitches
`namespace utauPlugin`

mode1のピッチ数列を扱います．

必要な操作は全てNoteにメソッドが定義されているため，
通常はここに記載のあるメソッドを利用する必要はありません．
***
#### `Pitches(string pitches)`
','区切りの文字列を受け取り`List<int>`で初期化します．
""は0として扱います．
***
#### `void Set(string pitches)`
#### `void Set(List<int> pitches)`
値を変更します．
***
#### `Type Get()`
値を返します．
***
#### `Boolean IsChanged()`
一度でもSetすればtrue,そうでなければfalseを返します．