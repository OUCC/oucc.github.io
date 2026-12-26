---
title: Brainfuck by Template Meta Programming
description: 古典的テンプレートメタプログラミングで全てをしばく
category: tech
author: standard
tags:
  - advent-calendar
  - c-cpp
---

この記事は [OUCC Advent Calendar 2026](https://adventar.org/calendars/13297) の21日目の記事です。TMPで遊んだ話をします。C++のtemplateに関する知識をある程度前提としています。

初めましてStandardです。高3の頃にハマったTMPを勉強しなおしていろいろした話をこれからしていこうと思います。

## TMPとは？

普通のテンプレートの使い方はみなさんご存じですね。

```c++
template<typename T> T add(const T& lhs, const T& rhs) {
  return lhs + rhs;
}

int main() {
  assert(add(1, 2) == 3);
  assert(add<std::string>("abc", "def") == "abcdef");
  return 0;
}
```

つまり複数の型に対するオーバーロードをコンパイル時に生成する代物です。用語を使って説明するとコンパイル時に、実際に呼ばれている関数を確認し定義されているテンプレート関数を設計図としてそれをインスタンス化することでコードが生成されます。この時、プログラム中の`typename T`をテンプレート引数と呼びます。

あまり使われることはありませんが、テンプレート引数には型以外にも具体的な値を取ることができます(`std::get`等)、他にも`class`もテンプレート化することができます(みなさんがよく使っている`std::vector`等のコンテナが代表例です)。

このコンパイル時に設計図からコードや型を生成するという仕組みを悪用して、コンパイル時に計算し結果を出すために使うという手法がTemplate Meta Programming(TMP)です。後ほど一緒に証明しますが、これはチューリング完全であることが知られています(チューリング完全、好きですよね？)。
なお現代のC++には素直にコンパイル時計算を書ける`constexpr`や`consteval`、他にも`concepts`という機能で`requires`というキーワードを書くことで素直に書ける仕組みがありますが、この記事ではそれらを縛っています(理由はそれ使うと面白くないので)。追加で個人的な理由から`auto`及び`auto`キーワードを使用する戻り値型の後置記法も縛ります。

まず、TMPでは型とは変数であり変数とは型です。
どういうことかというと、例えば以下のような構造体を定義します。

```c++
template<int N> struct Num {};
template<char... Cs> struct Str {};
```

この`char... Cs`は可変長テンプレート引数宣言で要するに可変長引数のテンプレート版だと思ってもらえれば大丈夫です。これを宣言することで例えば`Num<114514>`や`Num<364364>`のような数値を扱えたり、`Str<'H', 'e', 'l', 'l', 'o'>`のように文字列を扱うことができます。

型がデータなので、関数は型を変換(計算)するだけの代物になります。つまり、本質部分は引数型と戻り値型の宣言だけであり、実体は不要です。そこで`decltype`と`std::declval`という機能を使ってデータを扱わず型だけで進めていきます。`decltype`は、式を実際に実行せずに評価結果の型だけをコンパイル時に取り出すという機能で、例えば`decltype`の中に関数呼び出しを書くと関数本体が定義されていなくてもコンパイル時にエラーにならずに戻り値型だけを取り出すことができます。それに対して`std::declval`を使えば`std::declval<T>()`と使うことで`T`の型を持つが実体を持たない値(のようなもの)を作り出すことができます。

プログラムにはif文が必要です。TMPをする際にif文の代わりとして使うのがtemplateの機能であるSFINAE(Substitution Failure Is Not An Error)と`std::enable_if`です。例えば、`Num<N>`の偶奇を判定する仕組みを考えると
```c++
template<int V> struct Num {};

struct Even {};
struct Odd  {};

// N が偶数のときだけ候補に残る関数宣言
template<int N, typename std::enable_if<(N % 2 == 0), std::nullptr_t>::type = nullptr>
Even check_parity(Num<N>);

// N が奇数のときだけ候補に残る関数宣言
template<int N, typename std::enable_if<(N % 2 != 0), std::nullptr_t>::type = nullptr>
Odd check_parity(Num<N>);

// コンパイル時に選ばれた戻り値型を static_assert で検証
static_assert(std::is_same<decltype(check_parity(Num<4>())), Even>::value);
static_assert(std::is_same<decltype(check_parity(Num<7>())), Odd>::value);
```

`std::enable_if`は`std::enable_if<条件, 型>`という形で使い、条件が`false`の場合は展開が失敗しSFINAEにより他の定義が検証されます。条件が`true`の場合は展開に成功し、`std::enable_if`が第2引数の型になります。
ここで、`nullptr_t`イディオムというのを使っています。`std::enable_if`本来の使い方は、`std::enable_if<条件, 戻り値型>`等と書いて戻り値型を書くところに置いてSFINAEを制御するのですが、`nullptr_t`イディオムではテンプレート引数宣言の第2引数に`std::enable_if<条件, std::nullptr_t>::type = nullptr`と宣言することで戻り値のような関係のない場所に余計な要素を増やすことを防げます。さらに、`int`などではなく`nullptr`以外の値を持たない`std::nullptr_t`を使うことで、ユーザーが誤って`42`や`true`のような別値を渡す事故や他のオーバーロードとの衝突を防げます。

また、ループは再帰＋オーバーロードで表現します。`Str<C, Cs...>`のようにパターンマッチするとパラメータパックの先頭1文字`C`と残りの列`Cs...`に分解できるので、`decltype(自分自身(std::declval<Str<Cs...>>(), ...))`を返す宣言と、空になった終端`Str<>`用のオーバーロードを並べることでループが書けます。コンパイル後に中身を表示する部分だけは普通の関数を書き、C++17の折りたたみ式(`((std::putchar(Cs)), ...);`のようにパックの全要素へ順に式を適用する構文)で出力しています。

以上の道具を前提として、実際にプログラミングAのミニ課題をTMPで解いていきます。

## プログラミングAのミニ課題をTMPで解く

以下前提とするヘッダ

```c++
#include <type_traits>
#include <utility>
#include <cstddef>
#include <cstdio>
```

### 第1問
```
キーボードから整数の⼊⼒を受け付け、その値が2の倍数の場合に「multiple of two」を表⽰し、
10の倍数の場合には「multiple of ten」のみを表⽰するプログラムを作成せよ。
2の倍数でも10の倍数でもない場合には何も表⽰しなくて良い。
```

先ほどの`std::enable_if`入門編ですね。説明していませんでしたが、`std::enable_if<>::type`には`std::enable_if_t<>`、`std::is_same<>::value`には`std::is_same_v<>`という略記法があり機能は何も変わりません。

解答
```c++
template<int V> struct Num {};

struct MultipleOfTen   { static constexpr const char *text = "multiple of ten"; };
struct MultipleOfTwo   { static constexpr const char *text = "multiple of two"; };
struct Nothing         { static constexpr const char *text = ""; };

template<int N, std::enable_if_t<(N % 2 == 0 && N % 10 != 0), std::nullptr_t> = nullptr>
MultipleOfTwo solve(Num<N>);

template<int N, std::enable_if_t<(N % 10 == 0), std::nullptr_t> = nullptr>
MultipleOfTen solve(Num<N>);

template<int N, std::enable_if_t<(N % 2 != 0 && N % 10 != 0), std::nullptr_t> = nullptr>
Nothing solve(Num<N>);

int main() {
  // コンパイル時に答えを生成できているか検証
  static_assert(std::is_same_v<decltype(solve(Num<10>())), MultipleOfTen>);
  static_assert(std::is_same_v<decltype(solve(Num<6>())), MultipleOfTwo>);
  static_assert(std::is_same_v<decltype(solve(Num<5>())), Nothing>);

  std::puts(decltype(solve(Num<10>()))::text); 
  std::puts(decltype(solve(Num<6>()))::text);
  std::puts(decltype(solve(Num<5>()))::text);
  return 0;
}
```

### 第2問
```
スペースを含む⽂字列を受け取り、逆順に表⽰するプログラムを作れ、
例えばabc defと⼊⼒した場合にはfed cbaと出⼒する。
```

再帰を使ったループを使えばこういうこともTMPで可能になります。

解答
```c++
// 文字列
template<char... Cs> struct Str {};
template<char... Cs> void puts_Str(Str<Cs...>) { ((std::putchar(Cs)), ...); std::putchar('\n'); }

// 終端
template<char... Rcs>
Str<Rcs...> reverse(Str<>, Str<Rcs...>);

// CをCsからRcsの先頭に移動させる
template<char C, char... Cs, char... Rcs>
decltype(reverse(std::declval<Str<Cs...>>(), std::declval<Str<C, Rcs...>>()))
reverse(Str<C, Cs...>, Str<Rcs...>);

int main() {
  static_assert(std::is_same_v<decltype(reverse(Str<'H', 'e', 'l', 'l', 'o'>(), Str<>())), Str<'o', 'l', 'l', 'e', 'H'>>);
  puts_Str(decltype(reverse(Str<'H', 'e', 'l', 'l', 'o', ',', ' ', 'w', 'o', 'r', 'l', 'd', '!'>(), Str<>()))());
  return 0;
}
```

## TMPでBrainfuckエンジンを作ってチューリング完全であることを証明する

まずは基本データ型を定義します。これらはそれぞれ値、文字列、バイト列を保持します。

```c++
template<int V>               struct Num     {};
template<char... Cs>          struct Str     {};
template<unsigned char... Bs> struct Bytes   {};
```

次に、プログラムを`Str<'+', '<', '-'>`とか書いていたら日が暮れるので文字列リテラルを`Str<>`型に変換する仕組みを作ります。

```c++
// 文字列をTMPのStr文字列に変換する処理
// 文字列リテラルを保持する型
template<const char* S> struct CStrRef {};

// S[I] == \0になるまでIを進めてS[I]をStr<Acc...>に溜めていく
template<const char *S, int I, char... Acc, std::enable_if_t<(S[I] == '\0'), std::nullptr_t> = nullptr>
Str<Acc...> to_str(CStrRef<S>, Num<I>, Str<Acc...>);

template<const char *S, int I, char... Acc, std::enable_if_t<(S[I] != '\0'), std::nullptr_t> = nullptr>
decltype(to_str(CStrRef<S>{}, Num<I + 1>{}, Str<Acc..., S[I]>{}))
to_str(CStrRef<S>, Num<I>, Str<Acc...>);
```

Brainfuckエンジンに必要なのは、プログラムの内容と位置を保持するテープ、現在のメモリの内容と位置を保持するメモリテープ、入力ストリーム、出力ストリームです。なのでまずはプログラムテープから定義していきましょう。

```c++
// プログラムテープ
// プログラムの終端
struct CodeEnd {};
// プログラムの位置と内容を保持する構造体
template<typename LeftRev, char Cur, typename Right> struct Code {};

// 空のプログラム(実行終了)
CodeEnd make_code(Str<>);
// 始端
template<char C, char...Cs> Code<Str<>, C, Str<Cs...>> make_code(Str<C, Cs...>);
// 終端(実行終了)
template<typename L, char Cur> CodeEnd code_next(Code<L, Cur, Str<>>);
// 中間(Curを読みだしてLsと一緒に左に送る、右側の先頭のRをCurに)
template<char... Ls, char Cur, char R, char... Rs>
Code<Str<Cur, Ls...>, R, Str<Rs...>> code_next(Code<Str<Ls...>, Cur, Str<R, Rs...>>);

// 左が空なので戻れない
template<char Cur, typename R>
CodeEnd code_prev(Code<Str<>, Cur, R>);
// 左にプログラムが残っている場合
template<char L, char... Ls, char Cur, char... Rs>
Code<Str<Ls...>, L, Str<Cur, Rs...>> code_prev(Code<Str<L, Ls...>, Cur, Str<Rs...>>);
```

先ほどの`reverse`関数と同じように、移動先の文字列から先頭を一つだけ取り出してそれを移動させることでプログラム読み出しヘッドの移動を実現します。そして、これと同じようにメモリテープの移動・読み出し・書き込みも実現できます。

```c++
// メモリテープ
template<typename LeftRev, unsigned char Cur, typename Right> struct Tape {};

// 右に何もない場合の右移動で0を生やす
template<unsigned char Cur, unsigned char... Ls>
Tape<Bytes<Cur, Ls...>, 0, Bytes<>> tape_right(Tape<Bytes<Ls...>, Cur, Bytes<>>);
// 右側にテープがある場合
template<unsigned char Cur, unsigned char... Ls, unsigned char R, unsigned char... Rs>
Tape<Bytes<Cur, Ls...>, R, Bytes<Rs...>> tape_right(Tape<Bytes<Ls...>, Cur, Bytes<R, Rs...>>);

// 左側も同様
template<unsigned char Cur, unsigned char... Rs>
Tape<Bytes<>, 0, Bytes<Cur, Rs...>> tape_left(Tape<Bytes<>, Cur, Bytes<Rs...>>);
template<unsigned char L, unsigned char... Ls, unsigned char Cur, unsigned char... Rs>
Tape<Bytes<Ls...>, L, Bytes<Cur, Rs...>> tape_left(Tape<Bytes<L, Ls...>, Cur, Bytes<Rs...>>);

// 現在地の値を1増やす
template<typename L, unsigned char Cur, typename R>
Tape<L, static_cast<unsigned char>(Cur + 1), R> tape_inc(Tape<L, Cur, R>);
// 1減らす
template<typename L, unsigned char Cur, typename R>
Tape<L, static_cast<unsigned char>(Cur - 1), R> tape_dec(Tape<L, Cur, R>);

// 現在地の値をValにセット
template<int Val, typename L, unsigned char Cur, typename R>
Tape<L, static_cast<unsigned char>(Val), R> tape_set(Num<Val>, Tape<L, Cur, R>);
```

さっきの`Code`の場合と違う所は、次に進むべき場所に何もない場合、自分のいたところを前に送って自己位置を新しく0として生成する所です。これにより、処理系が許す限り左右に無限のテープ移動を実現することができます。
次は、プログラムの実装部分に入っていきます。まず初めに角括弧同士のジャンプ処理です。

```c++
// 対応する括弧'[', ']'同士のジャンプ

// 前に進める
// コード終端なら終端
template<int Depth> CodeEnd jump_fwd(CodeEnd, Num<Depth>);

// Depthが0で']'を発見し、ジャンプ終了
template<typename L, typename R>
decltype(code_next(std::declval<Code<L, ']', R>>())) jump_fwd(Code<L, ']', R>, Num<0>);

// ']'を発見したらDepth--
template<typename L, typename R, int Depth, std::enable_if_t<(Depth > 0), std::nullptr_t> = nullptr>
decltype(jump_fwd(code_next(std::declval<Code<L, ']', R>>()), Num<Depth - 1>{})) jump_fwd(Code<L, ']', R>, Num<Depth>);

// '['を発見したらDepth++
template<typename L, typename R, int Depth>
decltype(jump_fwd(code_next(std::declval<Code<L, '[', R>>()), Num<Depth + 1>{})) jump_fwd(Code<L, '[', R>, Num<Depth>);

// '['でも']'でもない場合は何もせず次
template<typename L, char C, typename R, int Depth, std::enable_if_t<(C != '[' && C != ']'), std::nullptr_t> = nullptr>
decltype(jump_fwd(code_next(std::declval<Code<L, C, R>>()), Num<Depth>{})) jump_fwd(Code<L, C, R>, Num<Depth>);

/**************************************************************************************************/
// 後ろへ飛ぶ
// コード終端なら終端
template<int Depth> CodeEnd jump_bwd(CodeEnd, Num<Depth>);

// Depthが0で'['を発見し、ジャンプ終了
template<typename L, typename R>
decltype(code_next(std::declval<Code<L, '[', R>>())) jump_bwd(Code<L, '[', R>, Num<0>);

// '['を発見した場合Depth--して前へ
template<typename L, typename R, int Depth, std::enable_if_t<(Depth > 0), std::nullptr_t> = nullptr>
decltype(jump_bwd(code_prev(std::declval<Code<L, '[', R>>()), Num<Depth - 1>{})) jump_bwd(Code<L, '[', R>, Num<Depth>);

// ']'を発見した場合Depth++して前へ
template<typename L, typename R, int Depth>
decltype(jump_bwd(code_prev(std::declval<Code<L, ']', R>>()), Num<Depth + 1>{})) jump_bwd(Code<L, ']', R>, Num<Depth>);

// '['でも']'でもない場合は何もせず前
template<typename L, char C, typename R, int Depth, std::enable_if_t<(C != '[' && C != ']'), std::nullptr_t> = nullptr>
decltype(jump_bwd(code_prev(std::declval<Code<L, C, R>>()), Num<Depth>{})) jump_bwd(Code<L, C, R>, Num<Depth>);
```

これについて少し解説を入れるのならば、通常の実行状態ではなく、`jump_fwd`または`jump_bwd`という状態があると考え、それに`Depth`という要素が付属しています。`Depth`は入れ子の括弧の深さを記録することで、`Depth == 0`で対応する括弧を発見するまで前(または後ろ)に進み続けるという動作を可能にしています。

次に本題の実行ですがこれは見たまんまなので解説は省略します。

```c++
// マシン状態
// C: コード, T: テープ, In: 入力, Out: 出力
template<typename C, typename T, typename In, typename Out> struct State {};

// 1ステップ実行
// コード終端ならそのまま返却して終了
template<typename T, typename In, typename Out>
State<CodeEnd, T, In, Out> step(State<CodeEnd, T, In, Out>);

// '>'
template<typename L, typename R, typename T, typename In, typename Out>
State<decltype(code_next(std::declval<Code<L, '>', R>>())), decltype(tape_right(std::declval<T>())), In, Out>
step(State<Code<L, '>', R>, T, In, Out>);

// '<'
template<typename L, typename R, typename T, typename In, typename Out>
State<decltype(code_next(std::declval<Code<L, '<', R>>())), decltype(tape_left(std::declval<T>())), In, Out>
step(State<Code<L, '<', R>, T, In, Out>);

// '+'
template<typename L, typename R, typename T, typename In, typename Out>
State<decltype(code_next(std::declval<Code<L, '+', R>>())), decltype(tape_inc(std::declval<T>())), In, Out>
step(State<Code<L, '+', R>, T, In, Out>);

// '-'
template<typename L, typename R, typename T, typename In, typename Out>
State<decltype(code_next(std::declval<Code<L, '-', R>>())), decltype(tape_dec(std::declval<T>())), In, Out>
step(State<Code<L, '-', R>, T, In, Out>);

// '.'
template<typename L, typename R, typename TL, unsigned char Cur, typename TR, typename In, char... Outs>
State<decltype(code_next(std::declval<Code<L, '.', R>>())), Tape<TL, Cur, TR>, In, Str<Outs..., static_cast<char>(Cur)>>
step(State<Code<L, '.', R>, Tape<TL, Cur, TR>, In, Str<Outs...>>);

// ',' (入力あり)
template<typename L, typename R, typename T, char C, char... Cs, typename Out>
State<decltype(code_next(std::declval<Code<L, ',', R>>())),
  decltype(tape_set(Num<static_cast<unsigned char>(C)>{}, std::declval<T>())), Str<Cs...>, Out>
step(State<Code<L, ',', R>, T, Str<C, Cs...>, Out>);

// ',' (入力なし)
template<typename L, typename R, typename T, typename Out>
State<decltype(code_next(std::declval<Code<L, ',', R>>())), decltype(tape_set(Num<0>{}, std::declval<T>())), Str<>, Out>
step(State<Code<L, ',', R>, T, Str<>, Out>);

// '[' (ループ継続)
template<typename L, typename R, typename TL, unsigned char Cur, typename TR, typename In, typename Out,
  std::enable_if_t<(Cur != 0), std::nullptr_t> = nullptr>
State<decltype(code_next(std::declval<Code<L, '[', R>>())), Tape<TL, Cur, TR>, In, Out>
step(State<Code<L, '[', R>, Tape<TL, Cur, TR>, In, Out>);

// '[' (ループ終了)
template<typename L, typename R, typename TL, unsigned char Cur, typename TR, typename In, typename Out,
  std::enable_if_t<(Cur == 0), std::nullptr_t> = nullptr>
State<decltype(jump_fwd(code_next(std::declval<Code<L, '[', R>>()), Num<0>())), Tape<TL, Cur, TR>, In, Out>
step(State<Code<L, '[', R>, Tape<TL, Cur, TR>, In, Out>);

// ']' (ループ継続)
template<typename L, typename R, typename TL, unsigned char Cur, typename TR, typename In, typename Out,
  std::enable_if_t<(Cur != 0), std::nullptr_t> = nullptr>
State<decltype(jump_bwd(code_prev(std::declval<Code<L, ']', R>>()), Num<0>())), Tape<TL, Cur, TR>, In, Out>
step(State<Code<L, ']', R>, Tape<TL, Cur, TR>, In, Out>);

// ']' (ループ終了)
template<typename L, typename R, typename TL, unsigned char Cur, typename TR, typename In, typename Out,
  std::enable_if_t<(Cur == 0), std::nullptr_t> = nullptr>
State<decltype(code_next(std::declval<Code<L, ']', R>>())), Tape<TL, Cur, TR>, In, Out>
step(State<Code<L, ']', R>, Tape<TL, Cur, TR>, In, Out>);

// コメント等の読み飛ばし
template<typename L, char C, typename R, typename T, typename In, typename Out,
  std::enable_if_t<(C != '>' && C != '<' && C != '+' && C != '-' &&
    C != '.' && C != ',' && C != '[' && C != ']'), std::nullptr_t> = nullptr>
State<decltype(code_next(std::declval<Code<L, C, R>>())), T, In, Out>
step(State<Code<L, C, R>, T, In, Out>);
```

次に、実際にコードを実行するコードと、出力を表示するためのコードを書いて完了です。

```c++
// 実際にコードを評価するrun関数(説明のために置いているだけで使わない)
// コード終端
template<typename T, typename In, typename Out>
State<CodeEnd, T, In, Out> run(State<CodeEnd, T, In, Out>);

// 実行
template<typename C, typename T, typename In, typename Out,
  std::enable_if_t<!std::is_same_v<C, CodeEnd>, std::nullptr_t> = nullptr>
decltype(run(step(std::declval<State<C, T, In, Out>>())))
run(State<C, T, In, Out>);
```

```c++
// 出力を取得
template<typename C, typename T, typename In, typename Out>
Out get_output(State<C, T, In, Out>);

// 表示
template<char... Cs>
void print_str(Str<Cs...>) {
    ((std::putchar(Cs)), ...);
}

template<const char *Program, typename Input>
using InitState = State<decltype(make_code(to_str(CStrRef<Program>(), Num<0>(), Str<>()))),
  Tape<Bytes<>, 0, Bytes<>>, Input, Str<>>;

template<const char *Program, typename Input = Str<>>
using GetOutput = decltype(get_output(run(InitState<Program, Input>())));

// Hello World!のサンプルコード
inline constexpr char kHelloBF[] =
    "++++++++[>++++[>++>+++>+++>+<<<<-]>+>+>->>+[<]<-]"
    ">>.>---.+++++++..+++.>>.<-.<.+++.------.--------.>>+.>++.";

int main() {
  // 実行
  using HelloOutput = GetOutput<kHelloBF>;
  static_assert(std::is_same_v<HelloOutput,
    Str<'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd', '!', '\n'>>);

  print_str(HelloOutput());
  return 0;
}
```

実行する際にはgccなら`-ftemplate-depth=10000`のオプションを付けてコンパイルすると実行できるはずです(テンプレート再帰上限を緩和してコンパイルできるようにするため)。ですが、このままだと長いプログラムになった時にステップ数に比例して再帰が深くなりすぎてメモリ使用量が増えすぎ、コンパイルができなくなってしまうのでコードを2分割しながら実行していくことを考えます。

```c++
// プログラム実行の際、templateの再帰が深くなりすぎることを防止するための処理
// コード終端
template<int K, typename T, typename In, typename Out>
State<CodeEnd, T, In, Out> run_pow2(Num<K>, State<CodeEnd, T, In, Out>);

// ステップ分割終了後通常実行
template<typename C, typename T, typename In, typename Out,
  std::enable_if_t<!std::is_same_v<C, CodeEnd>, std::nullptr_t> = nullptr>
decltype(step(std::declval<State<C, T, In, Out>>()))
run_pow2(Num<0>, State<C, T, In, Out>);

// 入れ子のステップ分割処理
template<int K, typename C, typename T, typename In, typename Out,
    std::enable_if_t<(K > 0 && !std::is_same_v<C, CodeEnd>), std::nullptr_t> = nullptr>
decltype(run_pow2(Num<K - 1>(), run_pow2(Num<K - 1>(), std::declval<State<C, T, In, Out>>())))
run_pow2(Num<K>, State<C, T, In, Out>);

template<const char *Program, int Pow = 14, typename Input = Str<>>
using GetOutputPow2 = decltype(get_output(run_pow2(Num<Pow>(), InitState<Program, Input>())));
```

ここで、`Num<K>`は分割の回数を表します。例えば4ステップで終わるコードを実行したときに
- `run(状態1)`を評価
  - `run(状態2)`を評価
    - `run(状態3)`を評価
      - `run(状態4)`を評価
        - `run(CodeEnd)`を評価
        - 戻り値型は`CodeEnd`
      - 戻り値型は`CodeEnd`
    - 戻り値型は`CodeEnd`
  - 戻り値型は`CodeEnd`
- 戻り値型は`CodeEnd`
- 最後まで実行し終わって`State`が帰ってきたので`get_output`で出力を取り出し

と、ステップ数に対して比例するように再帰していたのが`run_pow2`を使うことで(`Pow`の値は2とする)

- `run_pow2(Num<2>, 状態1)`を評価
  - `run_pow2(Num<1>, run_pow2(Num<1>, 状態1))`を評価
    - `run_pow2(Num<1>, run_pow2(Num<0>, run_pow2(Num<0>, 状態1)))`を評価
    - 引数が評価できるようになったので、`run_pow2(Num<1>, 状態3)`を評価
      - `run_pow2(Num<0>, run_pow2(Num<0>, 状態3))`を評価
      - 引数を評価して、`run_pow2(Num<0>, 状態4)`を評価
      - 戻り値型は`CodeEnd`
    - 戻り値型は`CodeEnd`
  - 戻り値型は`CodeEnd`
- 戻り値型は`CodeEnd`
- `get_output`で出力取り出し

このようにステップ数をNとしたときに再帰の深さがlogNのオーダーで増えていくのでコンパイルできるようになります。

Brainfuckがチューリング完全であることは定義より自明なので、これでC++のtemplate構文がチューリング完全であることが証明できました！最後に、いくつかのAIに考えさせたBrainfuckコードを置いておきます。
ちなみに、TMPのコンパイルは本来そういう用途でないものを無理やり使っているのでメモリをとてつもなく使うので注意してください。
ここまで読んでくださりありがとうございました😘

```c++
inline constexpr char kEuler4BF[] =
    "++++++++++++++++++++++++++++++++++++++++++++++++++.----.[-]++++>+>+>+>+>+>+"
    "<<<<<<[->>>>>>><[>++++++++++<-]>>+++++++<[->-[>+>>]>[+[-<+>]>+>>]<<<<<]"
    ">[-]>[<<<+>>>-]>[<<<+>>>-]<<<<<[>>++++++++++<<-]>>>++++++<[->-[>+>>]>"
    "[+[-<+>]>+>>]<<<<<]>[-]>[<<<<+>>>>-]>[<<<+>>>-]<<<<<<[>>>++++++++++<<<-]"
    ">>>>+++++<[->-[>+>>]>[+[-<+>]>+>>]<<<<<]>[-]>[<<<<<+>>>>>-]>[<<<+>>>-]"
    "<<<<<<<[>>>>++++++++++<<<<-]>>>>>++++<[->-[>+>>]>[+[-<+>]>+>>]<<<<<]"
    ">[-]>[<<<<<<+>>>>>>-]>[<<<+>>>-]<<<<<<<<[>>>>>++++++++++<<<<<-]>>>>>>+++"
    "<[->-[>+>>]>[+[-<+>]>+>>]<<<<<]>[-]>[<<<<<<<+>>>>>>>-]>[<<<+>>>-]"
    "<<<<<<<<<[>>>>>>++++++++++<<<<<<-]>>>>>>>++<[->-[>+>>]>[+[-<+>]>+>>]"
    "<<<<<]>[-]>[<<<<<<<<+>>>>>>>>-]>+++++++++++++++++++++++++++++++++++++++++"
    "+++++++.[-]<<<<<<<<<<]";
// GetOutputPow2<kEuler4BF, 14> -> 出力: 2.7182
// コンパイル時間: cl.exe(MSVC)で106.03秒

inline constexpr char kFib10BF[] =
    "++++++++++>>+<<[->>[>+>+<<-]>>[<<+>>-]<>++++++++++<[->-[>+>>]>"
    "[+[-<+>]>+>>]<<<<<]>[-]>>[+++++++++++++++++++++++++++++++++++++++++"
    "+++++++.[-]]<++++++++++++++++++++++++++++++++++++++++++++++++.[-]"
    "++++++++++++++++++++++++++++++++.[-]<<<<[>>>+<<<-]>[<+>>>+<<-]"
    ">>[<<+>>-]<<<<]";
// GetOutputPow2<kFib10BF, 14> -> 出力: 1 1 2 3 5 8 13 21 34 55
// コンパイル時間: cl.exe(MSVC)で22.15秒
```

### 追記
Brainfuckプログラム全体のコード: https://gist.github.com/Standard8989/36f1556583ae61d158ce261b0f7685f1

参考リンク
- cpprefjp: https://cpprefjp.github.io/index.html
- std::enable_ifを使ってオーバーロードする時、enablerを使う？: https://qiita.com/kazatsuyu/items/203584ef4cb8b9e52462
