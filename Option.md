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
メニューバーに表示されるタイトルの名前です．セミコロン`;`を区切り文字としたリストを与えた場合，最初の要素がメニューバーの項目名，二個目以降の要素がサブメニューの項目名として扱われます．

#### strconstant CommandPanel_Font = "Arial"
CommandPanelで使用されるフォントです．日本語を表示したい場合，日本語に対応したフォントに上書きする必要があります．

#### constant    CommandPanel_Fontsize = 12
CommandPanelで使用されるフォントのサイズです．

#### constant    CommandPanel_WinHeight = 300
#### constant    CommandPanel_WinWidth = 300
パネルを新規作成した際の，パネルの高さと幅です．

#### strconstant CommandPanel_WinTitle = "\"[\"+IgorInfo(1)+\"] \"+GetDataFolder(1)"
パネルのタイトルとして表示される文字列です．単に"Panel"と出力させたい場合，ダブルクォーテーションを含めて`"\"Panel\""`とする必要があります．デフォルト値のように関数を使用することができます．

#### constant    CommandPanel_KeySwap    = 0
`Enter`と`Shift+Enter`の挙動を交換します．
Igor ProのSetVariableコントロールでは，上下キーや`Tab`のような，候補を選択に使われることの多いキーが`Enter`として扱われます．
このようなキーによる誤実行が多い場合には，このオプションを1に設定すると便利です．

#### constant    CommandPanel_IgnoreCase = 1
バッファの絞り込み(検索)を行う際に大文字小文字の違いを無視します．基本的にIgor Proのコマンドは大文字小文字を区別しないため，デフォルトで有効になっています．

#### strconstant CommandPanel_Complete   = "CommandPanel_Complete()"
補完時に呼ばれる関数の名称です．

#### strconstant CommandPanel_Execute    = "CommandPanel_Execute()"
コマンドの実行時に呼ばれる関数の名称です．

#### constant    CommandPanel_ClickSelect   = 0
バッファをクリックすると，その行がコマンドラインに送られます．

#### constant    CommandPanel_DClickSelect  = 1
バッファをダブルクリックすると，その行がコマンドラインに送られます．

#### constant    CommandPanel_DClickExecute = 0
バッファをダブルクリックすると，その行が実行されます．

#### constant CommandPanel_HistEraseDups = 0
コマンド履歴から，重複したコマンドを取り除きます．

#### constant CommandPanel_HistIgnoreDups = 0
実行したコマンドが直前に実行したコマンドと同一であるとき，コマンド履歴に記録しません．

#### constant CommandPanel_HistIgnoreSpace = 0
展開前のコマンドが半角空白から始まるとき，コマンド履歴に記録しません．

#### strconstant CommandPanel_HistIgnore = ";"
履歴に記録しないコマンドを指定できます．`*`をワイルドカードとするパターンを，`;`を区切り文字とするリストとして複数記録できます．
たとえば，`cd *;print *`とすると，フォルダ移動とprintコマンドの使用が記録されなくなります．