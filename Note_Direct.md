# Note
## Direct関連

$directは特殊なエントリで，UTAU上では$direct=trueと指定することになっていますが，

$direct=falseでも，$direct=aでも，記述があると全てtrueと同様の動作をします．

utauPlugin上では$direct=falseに変更されたノートは，Output時にDELETEされ，$direct値を持たないノートをINSERTします．
***

#### `void InitDirect(string direct)`
$directを初期化します．

***
#### `void SetDirect(string direct)`
$directを変更します．

***
#### `Boolean GetDirect()`
$directを返します．
値が定義されていない場合，初期値""を返します．

***
#### `Boolean DirectIsChanged()`
$directが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasDirect()`
$directがInitされていればture,されていなければfalseを返します．