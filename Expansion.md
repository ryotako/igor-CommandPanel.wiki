CommandPanelは，入力された文字列を実行する前に規則に従って文字列を展開します．基本的にはbashのエイリアス展開，ブレース展開，パス名展開に似た振る舞いをします．しかし，bashが入力を複数の単語に展開するのに対し，CommandPanelでは入力を複数の行に展開するのが異なります．Igor Proでは可変長引数を取る関数を作るのが困難であるため，このような挙動にしています．

### bashの展開 (ブレース展開)
![expand_shell](https://github.com/ryotako/igor-CommandPanel/wiki/figure/expand_shell.png)

### CommandPanelの展開 (ブレース展開)
![expand_igor](https://github.com/ryotako/igor-CommandPanel/wiki/figure/expand_igor.png)

### CommandPanelにおける展開の流れ
CommandPanelでは，以下の6種の展開が順に行われます．

![expand_flow](https://github.com/ryotako/igor-CommandPanel/wiki/figure/expand_flow.png)


## エイリアス展開
以下のような書式で、コマンドの別名(エイリアス)を設定することができます。
```
alias cp=Duplicate/O // cpをDuplicate/Oの別名に設定
Make wave
cp wave wave_cp
```

## ブレース展開

## パス名展開

## 強い/弱い行分割

## 括弧の補完