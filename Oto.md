# Oto
`namespace UtauVoiceBank`

oto.iniのデータを保持します．

***
#### `Oto()`
#### `Oto(string dirPath,string fileName,string alias,float offset,float pre, float ove,float vel,float blank)`
初期化．


|変数名|説明|
|:------------------|:-----------------------------------|
|`String DirPath`|音源のルートフォルダからの相対パス|
|`String FileName`|ファイル名|
|`String Alias`|エイリアス|
|`Float Offset`|オフセット(setParamでは左ブランク)|
|`Float Pre`|先行発声|
|`Float Ove`|オーバーラップ|
|`Float Vel`|子音部(setParamでは固定範囲)|
|`Float Blank`|ブランク(setParamでは右ブランク)|

#### `int GetWavLength()`
wavを解析しwav長(ms)を返します．
一度解析した場合値を保持し，2回目以降は保持した値を返します．

#### `float GetInverseBlank()`
右ブランク値の正負を判定します．

例) 
```CSharp
//wavLength = 1000
//Offset = 100
//Blank = 100
//の場合
GetInverseBlank(); //-800
```

```CSharp
//wavLength = 1000
//Offset = 100
//Blank = -800
//の場合
GetInverseBlank(); //100
```
