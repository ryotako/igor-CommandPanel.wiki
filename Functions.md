# 関数一覧
CommandPanel.ipfをIgor Proに読み込むことで使用可能になる関数の一覧です．
これらの関数を使うことでコマンドパネルをより便利にすることができます．

コマンドパネルはメニューバーからも起動することができるため，コマンドを自作しない場合にはこれらの関数を使用する必要はありません．


### CommandPanel_New()
新しいコマンドパネルを作成します．
メニューバーの`CommandPanel`から`New Command Panel`を選択した場合と同じ動作となります．

### CommandPanel_Execute(s)
文字列`s`をコマンドパネルに入力した場合と同じように解釈・実行します．実行時にコマンドパネルが存在している必要はありません．
戻り値として実行時に発生したエラーのエラーコードを返します．正常に終了した場合は0を返します．

### CommandPanel_GetLine()
最前面に存在するコマンドパネルの，コマンドラインに入力されている文字列を返します．
コマンドパネルが存在しない場合は空文字列を返します．

### CommandPanel_SetLine(s)
最前面に存在するコマンドパネルのコマンドラインに，文字列`s`を入力します．
コマンドパネルが存在しない場合は何も起こりません．

上記２つの関数を利用する簡単な例を示します．
```igorpro
Function repeat()
  CommandPanel_SetLine(CommandPanel_GetLine())
End
```
このような関数を定義してコマンドパネルで`print "hello" ; repeat`のようにコマンドを実行すると，実行後にコマンドラインの文字列が再入力されます．
つまり，`Enter`キーを連打することでコマンドが連続実行できるようになります．

### CommandPanel_GetBuffer()
コマンドパネルのバッファの内容をテキストウェーブとして返します．
コマンドパネルが存在しない場合には，最後に使われたバッファの内容を返します．

### CommandPanel_SetBuffer(w)
コマンドパネルのバッファにテキストウェーブ`w`をセットします．`w`に改行を含む文字列が含まれる場合は，コマンドパネルでの表示が崩れるので注意してください．

上記２つの関数を利用する簡単な例を示します．
```
Function head(n) // バッファの内容を上からn行に絞り込む
  Variable n
  Duplicate/FREE/T/R=[0,n-1] CommandPanel_GetBuffer() w
  CommandPanel_SetBuffer(w)
End

Function exebuf() // バッファの内容を上から順に実行する
  Sleep/T 1 // exebuf自身を呼び出してしまった際に，割り込みで停止させるために必要
  WAVE/T w=CommandPanel_GetBuffer()
  Variable i,N=DimSize(w,0)
  for(i=0;i<N;i+=1)
    CommandPanel_Execute(w[i])
  endfor
End
```

### CommandPanel_SelectedRow()
最前面のコマンドパネルの，選択されているバッファの行番号を返します．
コマンドパネルが存在しない場合は`NaN`を返します．

### CommandPanel_SelectRow(n)
最前面のコマンドパネルの，バッファの`n`行目を選択します．
コマンドパネルが存在しない場合は何も起こりません．



