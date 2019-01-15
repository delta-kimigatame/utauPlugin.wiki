# Note
## Region関連

#### `void InitRegion(string region)`
名前を付けた選択範囲の開始を初期化します．

***
#### `void SetRegion(string region)`
名前を付けた選択範囲の開始を変更します．

***
#### `string GetRegion()`
名前を付けた選択範囲の開始を返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean RegionIsChanged()`
名前を付けた選択範囲の開始が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasRegion()`
名前を付けた選択範囲の開始がInitされていればture,されていなければfalseを返します．