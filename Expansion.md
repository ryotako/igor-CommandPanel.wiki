CommandPanelは，入力された文字列を実行する前に規則に従って文字列を展開します．
(コマンドの実行後，Igor Proの標準のコマンドウィンドウには展開した結果得られるコマンドが表示されます．)

基本的にはbashのエイリアス展開，ブレース展開，パス名展開に似た振る舞いをします．しかし，bashが入力を**複数の単語**に展開するのに対して，CommandPanelでは入力を**複数の行**に展開する点が異なります．Igor Proでは可変長引数を取る関数を作るのが困難であるため，このような挙動にしています．

### bashの展開 (ブレース展開)
![expand_shell](https://github.com/ryotako/igor-CommandPanel/wiki/figure/expand_shell.png)

### CommandPanelの展開 (ブレース展開)
![expand_igor](https://github.com/ryotako/igor-CommandPanel/wiki/figure/expand_igor.png)

### CommandPanelにおける展開の流れ
CommandPanelでは，以下の6種の展開が順に行われます．

bashのような**エイリアス展開**，**ブレース展開**，**パス名展開**を行うことができます．
行単位での展開を制御するためにセミコロン`;`による通常のコマンドの分割(**弱い行分割**)に加え，連続したセミコロン`;;`による**強い行分割**を導入しています．

また，Igor Proでのユーザー定義関数の実行を簡単にするための**括弧の補完**が行われます．

![expand_flow](https://github.com/ryotako/igor-CommandPanel/wiki/figure/expand_flow.png)


## エイリアス展開
以下のような書式で、コマンドの別名(エイリアス)を設定することができます。
```
alias cp=Duplicate/O // cpをDuplicate/Oの別名に設定
Make wave
cp wave wave_cp // 実際に実行されるコマンドは Duplicate/O wave wave_cp
```

## ブレース展開
複数の単語をブレース`{}`の中にカンマ`,`で区切って並べることにより，bashのようなブレース展開を行います．`{a..z}`や`{1..3}`，`{1..9..2}`のような書式の，範囲の展開も可能です．

**しかし注意すべき点として，Igor Proにおいてはブレース展開はウェーブのリテラルの書式と競合します．**
そのためCommandPanel上でウェーブリテラルを書く場合には，バックスラッシュ"\"でブレースをエスケープする必要があります．

```
Make/O wave={1,2,3} // これは以下のように展開されてしまう．
// Make/O wave=1
// Make/O wave=2
// Make/O wave=3

Make/O wave=\{1,2,3} // 要素数3のウェーブが作成される． 
```

## パス名展開

## 強い/弱い行分割

## 括弧の補完