# Note
`namespace utauPlugin`
各ノートのデータを扱います．


***
#### `Note()`
初期化．

初期化されるパラメータは，num,length,lyric,noteNum,preの5つです．

|変数名|説明|
|:-------------------|:-----------------------------------|
|`Entry<string> Num`|セクションNo|
|`Entry<int> Length`|ノート長(tick)|
|`Entry<string> Lyric`|歌詞|
|`NoteNum noteNum`|音高|
|`Pre pre`|先行発声|
|`Entry<float> Ove`|オーバーラップ|
|`Entry<float> Stp`|STP|
|`Entry<int> Velocity`|子音速度|
|`Entry<int> Intensity`|音量|
|`Entry<int> Mod`|モジュレーション|
|`Entry<string> Flags`|フラグ|
|`Pitches pitches`|mode1のピッチ数列|
|`Entry<float> pbStart`|mode1のピッチ数列の開始位置|
|`Entry<string> pbType`|mode1のピッチ数列の間隔|
|`Mode2Pitch mode2Pitch`|mode2のピッチデータ一式|
|`Envelope envelope`|エンベロープ一式|
|`Vibrato vibrato`|ビブラートデータ一式|
|`Entry<string> Label`|ラベル|
|`Entry<Boolean> Direct`|$directの有無|
|`Entry<string> Region`|範囲の開始|
|`Entry<string> RegionEnd`|範囲の終わり|
|`Entry<float> AtPre`|@Pre 実際の先行発声値|
|`Entry<float> AtOve`|@Ove 実際のオーバーラップ値|
|`Entry<float> AtStp`|@STP 実際のSTP値|
|`Entry<string> AtAlias`|@Alias prefix.map等を適用した実際のエイリアス|
|`Entry<string> AtFileName`|@Filename 生成に使われるwavファイルの相対パス|
|`Dictionary<string,Entry<Object>> originalEntries`|オリジナルエントリー|
|`AliasData alias`|Lyricの解析結果(実装中)|
|`Note Prev`|一つ前のセッション|
|`Note Next`|一つ次のセッション|
|`static Dictionary<string,Object> originalEntriesDefaultValue`|独自エントリの初期値|

各パラメータがInit,Has,Set,Get,IsChangedが使えます．

具体的なAPIは[早見表](Note_Simplified)参照

ただし，セクションNo,ノート長,歌詞，音高，先行発声はノート初期化時に必ずInitされるためHasはありません．


#### `int GetMsLength()`
テンポとノート長から，ms単位のノート長を計算し返します．

#### `void ApplyOto(Dictionary<string,MapValue> map, Dictionary<string, Oto> oto)`
pre/oveをoto,mapに基づいて初期化します．

既に値が入っている場合は値の更新はしません．

#### `void InitAtParam(Dictionary<string,MapValue> map, Dictionary<string, Oto> oto)`
前のノートのノート長(ms)、テンポ、子音速度、原音設定値に基づいて@パラメータを算出します．
既に値が入っている場合は値の更新はしません．

#### `static void InitOriginalEntryDefault(string key, Object value)`
オリジナルエントリーの初期値を定義します．
