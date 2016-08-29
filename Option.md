CommandPanelでは，いくつかの定数を上書き(override)することにより，CommandPanel.ipfを直接変更することなしに挙動をカスタマイズすることができます．
定数の上書きは各エクスペリメントファイルのメインプロシージャウィンドウで行う必要があります．

たとえば，メインプロシージャウィンドウに以下のように記述します．
```
override strconstant CommandPanel_Menu = "Misc;-;(CommandPanel"
override strconstant CommandPanel_Font = "メイリオ"
override constant CommandPanel_Fontsize = 13
override constant CommandPanel_HistIgnoreDups = 1
```

この定数の上書きを自動化したい場合，拙作の[override.ipf](https://github.com/ryotako/igor-override)が便利です．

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
パネルを新規作成した場合の高さと幅です．

#### strconstant CommandPanel_WinTitle = "\"[\"+IgorInfo(1)+\"] \"+GetDataFolder(1)"
パネルのタイトルとして表示される文字列です．単に"Panel"と出力させたい場合，ダブルクォーテーションを含めて`"\"Panel\""`とする必要があります．デフォルト値のように関数を使用することができます．

#### constant    CommandPanel_KeySwap    = 0


#### constant    CommandPanel_IgnoreCase = 1

#### strconstant CommandPanel_Complete   = "CommandPanel_Complete()" // -> CommandPanel_Complete.ipf
#### strconstant CommandPanel_Execute    = "CommandPanel_Execute()"  // -> CommandPanel_Execute.ipf
#### constant    CommandPanel_ClickSelect   = 0
#### constant    CommandPanel_DClickSelect  = 1
#### constant    CommandPanel_DClickExecute = 0

#### constant CommandPanel_HistEraseDups = 0
#### constant CommandPanel_HistIgnoreDups = 0
#### constant CommandPanel_HistIgnoreSpace = 0
#### strconstant CommandPanel_HistIgnore = ";"
