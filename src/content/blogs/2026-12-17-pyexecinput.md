---
title: できるだけ少ない種類の文字でexec(input())
description: まとめ記事みたいになりました
author: koufu193
category: other
tags: [advent-calendar,python]
---

この記事は [OUCC Advent Calendar 2026](https://adventar.org/calendars/13297) の17日目の記事です。  
今回は exec(input()) をできるだけ少ない種類の文字で書く方法について考察します。

## ルール

Pythonでexec(input())やeval(input())、あるいはそれと同じような動作をするコードを書ければよいものとします。  
例えば、breakpointという関数を使えば以下のような手順で任意のコードを実行できます。

![](2026-12-17-pyexecinput/python3_breakpoint.png)

そのため、breakpoint()は要件を満たします。

## 9文字

exec(input())は10種類の文字を使用しているので、一文字減らした9文字で始めましょう。

まず、exec("exec(input())")を実行することにしましょう。こうすることで、"exec(input())"という文字列を表現できれば任意のコードを実行できたことになります。  
調査してみると、exec(chr(11+1+...)+chr(111+1+...)+...)のように表現すれば9文字で済むことがわかりました。

```python
exec(chr(11+11+11+11+11+11+11+11+11+1+1)+chr(111+1+1+1+1+1+1+1+1+1)+chr(11+11+11+11+11+11+11+11+11+1+1)+chr(11+11+11+11+11+11+11+11+11)+chr(11+11+11+1+1+1+1+1+1+1)+chr(11+11+11+11+11+11+11+11+11+1+1+1+1+1+1)+chr(11+11+11+11+11+11+11+11+11+11)+chr(111+1)+chr(111+1+1+1+1+1+1)+chr(111+1+1+1+1+1)+chr(11+11+11+1+1+1+1+1+1+1)+chr(11+11+11+1+1+1+1+1+1+1+1)+chr(11+11+11+1+1+1+1+1+1+1+1))
```

![](2026-12-17-pyexecinput/python3_9chars.png)

## 8文字

過去に参加したCTFで回答したものです。[^1]

```python
exec((((('exec(%%%%%%%%%%%%%%%%c%%%%%%%%c%%%%c%%c%c())'%(0xe00%0xcc))%(0xeccce0%0xcecc))%(0xeec%0xce))%(0xeeee%0xc0))%(0xc0cecce%0xe0cc))
```

![](2026-12-17-pyexecinput/python3_8chars.png)

少し詳しく解説したいと思います。  
%cは数字を文字コードとして文字に変換するものです。以下の例だと97をaという文字に変換しています。

```python
print(ord("a")) #97
print("%c"%97)  #a
```

さらに%を0xeec%0xecのように余りを求める際に使えばexec(input())が表現できるように思えます。しかし、うまくいきませんでした。  
というのも、0xcと0xeはともに偶数であるため、余りも偶数になってしまいます。そのため文字コードが奇数のi(105)とu(117)は表現できません。  
ここでUnicode正規化を利用します。[^2]Pythonでは変数名や関数名などの場合に限り、以下のような正規化が行われます。
- ﬁ->fi
- 𝙖,ａ->a

この手法で、iとuの代わりになる文字を探すとᵢ(7522)とᵤ(7524)が見つかりました。あとはecx0%で各数字を表現すればいいだけです。

## 7文字(私には無理でした)
関数を実行するには()が必要であるため、残りの5文字分をどうするか考えました。  
実際には以下のように()を用いずに関数を実行する方法もありますが、()を用いる場合より多くの文字が必要になってしまうため除外しました。
```python
#例1
help.__class__.__neg__=input
license.__class__.__or__=exec
license|-help
#例2
@exec
@input
class _:pass
```
コードを実行するのでexecまたはevalが必要になります。

evalを用いる場合、あと一文字分しか空きがありません。eval+一文字で実行できる関数はeval, all, lenしかなく、これらをうまく活用することはできませんでした。  
execを用いる場合、二文字分の空きがあります。この二文字分で以下の関数が利用できます。

- all
- chr
- exit
- hex
- id
- len
- max
- next
- oct
- repr
- set
- str(ﬆrとすれば可能)

このうち、hex以外は空きの二文字分が必要になり、exec(repr(repr(exec)))のように一つの引数しか渡せなくなります。そのためhex以外は不適です。  
hexについても、hex(数字)という形でしか呼び出せません。また、数字を表現するためには数字または演算子が必要になります。  
もし、最後の一つの空きに数字を用いた場合、先ほどと同じように一つの引数しか渡せなくなるため、不適です。  
「,」を用いれば複数引数を渡せますが、数字は表現できません。  
「=」はexec==execのようにして1を表現することはできますが、複数引数を渡すことはできません。  
「*」はfunc(*hex(11))のようにして複数引数を渡すことはできますが、数字を表現できません。  
ゆえにhexは不適です。

空きの二文字が全て記号の場合についても考慮しましたが、思いつきませんでした。

私は匙を投げました。

## 7文字(番外編1)

Python 2なら可能です。

![](2026-12-17-pyexecinput/python2_input.png)

Python 2でのinput()はPython 3でのeval(input())と同じ動作をします。[^3] そのため、7文字で記述可能です。

## 6文字(番外編2)

6文字でも可能な場合があります。

![](2026-12-17-pyexecinput/python3_help.png)

help()を実行したときに用いられるpagerが、外部コマンドを実行できる場合のみ可能となります。  
(画像では消えちゃっていますが)lessの場合だと、!idと入力すればidが実行されます。

## 番外編3
環境変数をいじっていいのであれば0文字で済みます。[^4]

![](2026-12-17-pyexecinput/python3_inspect.png)

## 最後に
7文字は可能なのだろうか......  
他言語でも同じようなことをしたいです。

[^1]: [SatokiCTF python8](https://github.com/satoki/satokictf_satoki_writeups/tree/main/Misc/python8)

[^2]: [Python 3での変数名の正規化の仕様](https://docs.python.org/ja/3/reference/lexical_analysis.html#non-ascii-characters-in-names)

[^3]: [Python 2でのinputの仕様](https://docs.python.org/ja/2/library/functions.html#input)

[^4]: [PYTHONINSPECTの仕様](https://docs.python.org/ja/3/using/cmdline.html#envvar-PYTHONINSPECT)
