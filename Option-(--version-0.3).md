**注意**

**定数の上書きによってオプションを設定する方式はversion 0.4で廃止されました.新しいバージョンではGUIでオプションを設定できます．**

CommandPanelでは，いくつかの定数を上書き(override)することにより，CommandPanel.ipfを直接変更することなしに挙動をカスタマイズすることができます．
定数の上書きは各エクスペリメントファイルのメインプロシージャウィンドウで行う必要があります．

たとえば，メインプロシージャウィンドウに以下のように記述します．
```
override strconstant CommandPanel_Menu = "Misc;-;(CommandPanel"
override strconstant CommandPanel_Font = "メイリオ"
override constant CommandPanel_Fontsize = 13
override constant CommandPanel_HistIgnoreDups = 1
```

この定数の上書きを自動化したい場合には[override.ipf](https://github.com/ryotako/igor-override)が便利です．

以下，上書き可能な数値定数・文字列定数をデフォルト値とともに示します．

## オプション一覧

#### strconstant CommandPanel_Menu = "CommandPanel"
メニューバーに表示されるタイトルの名前です．セミコロン`;`を区切り文字としたリストを与えた場合，最初の要素がメニューバーの項目名，二個目以降の要素がサブメニューの項目名として扱われます．たとえば以下のように設定すると，CommandPanelのメニューが「その他」メニューの内部に配置されます．
```igorpro
override strconstant CommandPanel_Menu = "Misc;-;(CommandPanel"
```

#### strconstant CommandPanel_Font = ""
CommandPanelで使用されるフォントです．空文字列を指定した場合，エクスペリメントのデフォルトのフォントが使用されます．

#### constant    CommandPanel_Fontsize = 13
CommandPanelで使用されるフォントのサイズです．

#### constant    CommandPanel_WinHeight = 300
#### constant    CommandPanel_WinWidth = 300
パネルを新規作成した際の，パネルの高さと幅です．

#### strconstant CommandPanel_WinTitle = "'['+IgorInfo(1)+'] '+GetDataFolder(1)"
パネルのタイトルとして表示される「文字列として解釈される文字列」を指定します．

文字列を戻り値とする関数が使用可能である代わりに，単に文字列を表示したい場合はダブルクォートで囲う必要があります．
たとえば単に"CommandPanel"と表示させたい場合，ダブルクォートを含めて`"\"CommandPanel\""`とする必要があります．文字列中でのダブルクォートの記述が冗長になるため，シングルクォートで代用することもできます．つまり，`"'CommandPanel'"`のように書くことができます．

#### constant    CommandPanel_KeySwap = 0
`Enter`と`Shift+Enter`の挙動を交換します．
Igor ProのSetVariableコントロールでは，上下キーや`Tab`のような，候補を選択に使われることの多いキーが`Enter`として扱われます．
このようなキーによる誤実行が多い場合には，このオプションを1に設定すると便利です．

#### constant    CommandPanel_IgnoreCase = 1
バッファの絞り込み(検索)を行う際に大文字小文字の違いを無視します．基本的にIgor Proのプロシージャでは大文字小文字を区別しないため，デフォルトで有効になっています．

#### constant CommandPanel_HistEraseDups = 0
コマンド履歴から，重複したコマンドを取り除きます．

#### constant CommandPanel_HistIgnoreDups = 0
実行したコマンドが直前に実行したコマンドと同一であるとき，コマンド履歴に記録しません．

#### constant CommandPanel_HistIgnoreSpace = 0
展開前のコマンドが半角空白から始まるとき，コマンド履歴に記録しません．

#### strconstant CommandPanel_HistIgnore = ";"
履歴に記録しないコマンドを指定できます．`*`をワイルドカードとするパターンを，`;`を区切り文字とするリストとして複数記録できます．
たとえば，`cd *;print *`とすると，フォルダ移動とprintコマンドの使用が記録されなくなります．