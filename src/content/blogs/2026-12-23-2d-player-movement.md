---
title: 2Dでのプレイヤーの動かし方の最適解
description: プレイヤーの動かすコードは何が良いのか考察します。
category: tech
author: roduki
tags:
  - advent-calendar
---

この記事は [OUCC Advent Calendar 2026](https://adventar.org/calendars/13297) の23日目の記事です。

## 2Dゲームでのプレイヤーの移動方法への違和感
皆さんはUnityなどのゲームエンジンを用いてゲーム制作を行ったことはあるでしょうか。

ゲームを作ってみようと思い、最初に2Dゲームを作り始めてみる人は多いと思います。そのとき、ゲームの種類によってはプレイヤーの移動方法を調べて実装してみると思うのですが、こう思ったことはないでしょうか。

「ちゃんと動くけど何か違う！」

よくゲームをプレイされる方ならより感じやすいと思うのですが、自分が実装したものだと、慣性がなく急に止まってしまったり、キーを押し始めた瞬間いきなり最高速になってしまったりと何かと違和感を感じると思います。僕は特にキーの切返しのときの速度の急激な変化に違和感を覚えました。

今回は2Dゲームを作るうえでプレイヤーを動かすための最適なコードを考えようというコーナーです。

とはいっても、Unityについてまだまだ勉強途中である僕が解説するので、「そんなのもうわかりきってるわ！」って方は軽く読み飛ばしてください。

## 最も簡単な実装方法

今回は横視点の2Dアクションで考えていきます。左右に歩いて、ジャンプして、重力で落ちてくる、あの動きです。

まずは左右の動きから考えていきましょう。おそらく、最も簡単でわかりやすい実装方法は、左右の動きをtransform.positionで座標を変更し、プレイヤーを動かす方法です。

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMove : MonoBehaviour
{
    [SerializeField] private float speed = 5f;      // 1秒間に進む距離

    private Rigidbody2D rb;

    private void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    private void Update()
    {
        Keyboard keyboard = Keyboard.current;
        if (keyboard == null) return;

        // 左右移動
        float x = 0f;
        if (Keyboard.current.aKey.isPressed) x -= 1f; // Aキーで左
        if (Keyboard.current.dKey.isPressed) x += 1f; // Dキーで右

        transform.position += new Vector3(x * speed * Time.deltaTime, 0f, 0f);
    }
}
```

しかしこの方法は、実際にやっていることは微小な距離のテレポートの繰り返しであり、壁に押し付けると壁に埋まってしまったり、壁を抜けてしまったりします。

## 速度を変える

先ほどの問題の解決策として、次は位置を直接書き換えるのではなく、`Rigidbody2D`の速度を変えてみます。変えるのは最後の一文だけです。

```csharp
private Rigidbody2D rb;

void Start()
{
    rb = GetComponent<Rigidbody2D>();
}

void Update()
{
    float direction = 0f;
    if (Keyboard.current.aKey.isPressed) direction = -1f; // Aキーで左
    if (Keyboard.current.dKey.isPressed) direction = 1f;  // Dキーで右

    rb.linearVelocityX = direction * speed;
}
```

速度を直接変えることで、座標を改変することはなくなり、実際に物理演算で動いてくれるのでちゃんと壁の手前で止まってくれます。

「これで完成では？」

と一瞬思ってしまいますが、実際に動かしてみると慣性がないため動きが硬くとても不自然です。

せっかく2Dゲームを作るなら、基盤であるプレイヤーの動きは滑らかな自然な動きにしたいですよね。

## 目標速へ徐々に近づける

慣性をつけるための方法はいたって簡単で、いきなり目標の速度に変えるのではなく、徐々に目標速へと近づけていく方法です。

```csharp
[SerializeField] private float acceleration = 20f; // 加速・減速の強さ

void Update()
{
    float direction = 0f;
    if (Keyboard.current.aKey.isPressed) direction = -1f; // Aキーで左
    if (Keyboard.current.dKey.isPressed) direction = 1f;  // Dキーで右

    float targetSpeed = direction * speed; // 目標の速度

    // 今の速度を、目標の速度に少しずつ近づける
    rb.linearVelocityX = Mathf.MoveTowards(
        rb.linearVelocityX, targetSpeed, acceleration * Time.deltaTime);
}
```

float型の変数`acceleration`は、加速・減速の強さを表しています。目標の速度を`targetSpeed`として設定したあと、`Mathf.MoveTowards`関数を用いることで、プレイヤーの速度を`acceleration`の早さで徐々に`targetSpeed`へと近づけています。

減速のときも、`targetSpeed`が0になるだけで、加速の時と何も変わりません。

ですが、このコードにもまだ改善点があります。正直これは個人によっての感じ方の差もあると思いますが、それは序盤でも説明したように、切り返しでの違和感です。厳密にいうと、僕が最初言っていた速度の急激な変化は確かにこのコードで修正されました。しかし、このコードだと次は、左を押しているのに、最初の間慣性によって右に滑り続けてしまうなどといった、もたつく違和感が生じてしまいます。

## 加速と減速の強さを状況によって変化させる

そこで、加速と減速の強さを状況によって変化させます。具体的には、切り返しのときだけ加速を強くすることで、滑らかさを残したまま、もたつく違和感をなくします。

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMove : MonoBehaviour
{
    [SerializeField] private float speed = 5f;             // 最高速
    [SerializeField] private float acceleration = 20f;     // 加速
    [SerializeField] private float deceleration = 20f;     // 減速
    [SerializeField] private float turnAcceleration = 60f; // 切り返し

    private Rigidbody2D rb;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        float direction = 0f;
        if (Keyboard.current.aKey.isPressed) direction = -1f; // Aキーで左
        if (Keyboard.current.dKey.isPressed) direction = 1f;  // Dキーで右

        float currentSpeed = rb.linearVelocityX;   // 今の速度
        float targetSpeed = direction * speed;     // 目標の速度

        // 状況に合わせて、変化の強さを選ぶ
        float rate;
        if (direction == 0f)
        {
            rate = deceleration;       // キーを離した
        }
        else if (direction * currentSpeed < 0f)
        {
            rate = turnAcceleration;   // 進行方向と逆を押した
        }
        else
        {
            rate = acceleration;       // 進行方向と同じ、または止まっている
        }

        rb.linearVelocityX = Mathf.MoveTowards(
            currentSpeed, targetSpeed, rate * Time.deltaTime);
    }
}
```

方法としてはいたって簡単でif文による場合分けです。

目標の方向である`direction`と現在の速度である`currentSpeed`を用いることにより、今がキーを離したのか、切り返しなのか、進行方向と同じ方向のキーを押している(または止まっている)のかを判別します。

判別した先でそれぞれ用意した加速・減速の強さを用い、状況によって加速・減速の強さを調整することができます。

これにより、だいぶ移動での違和感が消えました。

## ジャンプの実装

さあここまで来てやっと左右の動きができました。

次はジャンプです。

とはいってもジャンプの実装はいたって簡単で特に気を付けるべき点は1つだけです。

それは空中でスペースキーを押してもジャンプできないようにするだけです。それを気を付け実装したのが以下のコードです。わかりやすくするため、左右移動は慣性のない簡単な形に戻しています。

``` csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMove : MonoBehaviour
{
    [SerializeField] private float speed = 5f;              // 歩く速さ
    [SerializeField] private float jumpPower = 8f;          // ジャンプの強さ
    [SerializeField] private ContactFilter2D groundFilter;  // 地面の条件

    private Rigidbody2D rb;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        // 左右移動
        float direction = 0f;
        if (Keyboard.current.aKey.isPressed) direction = -1f; // Aキーで左
        if (Keyboard.current.dKey.isPressed) direction = 1f;  // Dキーで右
        rb.linearVelocityX = direction * speed;

        // ジャンプ（地面にいるときだけ）
        if (Keyboard.current.spaceKey.wasPressedThisFrame && rb.IsTouching(groundFilter))
        {
            rb.AddForce(Vector2.up * jumpPower, ForceMode2D.Impulse);
        }
    }
}
```

地面の判定と聞いて、最初に思いつくのはTagだと思います。
ところが、Terrariaのようなゲームでは、同じブロックが床にも壁にもなります。
Tagでは「どの面に触れたか」が分からないので、ブロックの横に触れただけでも跳べてしまいます。

そこで、「どんな接触を数えるか」を決める`ContactFilter2D`を使用しています。

`[SerializeField]`を付けると、Inspectorに`Ground Filter`という欄が出ます。
ここを開いて、次のように設定します。

- `Use Normal Angle`：チェックを入れる
- `Min Normal Angle`：45
- `Max Normal Angle`：135

角度は、触れた面がどちらを向いているかを表します。
右が0度、上が90度なので、45〜135度は「だいたい上を向いた面」です。
床は当てはまり、壁や天井は当てはまらないので、地面にいるときだけ跳べるようになります。

## 左右の移動もAddForceでよかったのでは？

ジャンプで`AddForce`を使ったので、「左右の移動も同じでいいのでは？」と思うかもしれません。`AddForce`は実際に物体に力を加えているので、慣性も勝手につき、よりリアルな動きになるように感じるかもしれません。実際に、これでも動きます。

```csharp
private float direction; // Updateで入力を入れておく

void FixedUpdate()
{
    rb.AddForce(Vector2.right * direction * movePower);
}
```

ところが、動かしてみると困ることが出てきます。

- **速くなり続ける**：押している間ずっと力が加わるので、最高速を自分で制限する必要がある
- **すぐに止まれない**：キーを離しても、摩擦で止まるまで滑る。空中ではほとんど減速しない
- **切り返しが重い**：逆を押しても、今の勢いを打ち消すまで曲がれない

1つずつ直していくと、結局は「目標の速度に近づける」処理を自分で書くことになります。
それなら、最初から速度を変えるほうが簡単です。

では、なぜジャンプは`AddForce`でいいのでしょうか。
ジャンプは、力を加えるのが**最初の一瞬だけ**だからです。あとは重力に任せればよく、途中で速さを調整する必要がありません。

- **一瞬だけ勢いをつけたい**（ジャンプ、吹き飛ばし）→ `AddForce`
- **押している間、思いどおりに操りたい**（歩く、走る）→ 速度を変える
- **滑る感じや重さを出したい**（車、宇宙船、氷の上）→ `AddForce`で動かし続ける

ただし、速度を変える方法にもデメリットは存在します。例えば、敵に攻撃されたときのノックバックなどを実装したいときに、移動キーを押すことで、敵に吹き飛ばされた勢いまで打ち消してしまいます。

## おわりに

位置を書き換えるだけの1行から始めて、壁で止まり、慣性がつき、切り返しも軽くなりました。またジャンプもできるようになり、快適にプレイヤーを動かせるようになったと思います。

ですが、さらに良くするならこんな改良があります。

- 移動の処理を`FixedUpdate`に分けて、物理演算とタイミングを合わせる
- 空中では加速を弱めて、地上と操作感を変える
- 歩くアニメーションをつけて、進む方向を向かせる
- スペースを早く離したら、低く跳ぶようにする
- 足場から離れた直後だけ、ジャンプを許す（コヨーテタイム）

「動かす」だけにとどまらず、「気持ちよく動かす」には意外とたくさんの工夫が必要です。是非皆さんも自分好みの動きを作ってみてください。

ここまで読んでくださりありがとうございました。
