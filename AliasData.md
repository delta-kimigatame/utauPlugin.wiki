# Note.AliasData
`namespace utauPlugin`

(将来的には)エイリアスの解析データを格納します．

現在はLyricから導出したエイリアスを格納しています．

必要な操作は全てNoteにメソッドが定義されているため，
通常はここに記載のあるメソッドを利用する必要はありません．

***
#### `AliasData()`
#### `AliasData(string atAlias)`
#### `AliasData(string lyric, string noteNum, Dictionary<string, MapValue> map)`
初期化．

3変数の場合，入力されてる歌詞とprefix.mapと音高から実際のエイリアスを求めます．

noteNumは`Note.GetNoteNumName()`で与えられる形の文字列です．

|変数名|説明|
|:------------------|:-----------------------------------|
|`String Alias`|エイリアス|


***
#### `void SetAliasFromAtAlias(string atAlias)`
#### `void SetAliasFromLyric(string lyric, string noteNum, Dictionary<string, MapValue> map)`
値を変更します．