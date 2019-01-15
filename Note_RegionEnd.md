# Note
## RegionEnd関連

#### `void InitRegionEnd(string regionEnd)`
名前を付けた選択範囲の終了を初期化します．

***
#### `void SetRegionEnd(string regionEnd)`
名前を付けた選択範囲の終了を変更します．

***
#### `string GetRegionEnd()`
名前を付けた選択範囲の終了を返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean RegionEndIsChanged()`
名前を付けた選択範囲の終了が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasRegionEnd()`
名前を付けた選択範囲の終了がInitされていればture,されていなければfalseを返します．