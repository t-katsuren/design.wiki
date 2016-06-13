Factory Method Pattern とは？
-----
> Factory Method パターン（ファクトリメソッド・パターン）[1]とは、GoF (Gang of Four; 四人組)によって定義されたデザインパターンの1つである。 Factory Method パターンは、他のクラスのコンストラクタをサブクラスで上書き可能な自分のメソッドに置き換えることで、 アプリケーションに特化したオブジェクトの生成をサブクラスに追い出し、クラスの再利用性を高めることを目的とする。

[Factory Method パターン -wikipedia](https://ja.wikipedia.org/wiki/Factory_Method_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

どゆこと？
-----
ファクトリを使用することで、オブジェクトのインスタンスを作る箇所での、依存度を下げることができる。たとえばクラスAのインスタンスをクラスBで取得する際、通常はこうする。

```java
class A {
    //何かしらの処理
}
```

```java
class B {
    method() {
        A a = new A();
    }
}
```

このコードではクラスBはクラスAに依存している。"A" というクラスを、そのまま変数の型に使用しているのと、A クラスのコンストラクタに直接アクセスしているから。クラスAのサブクラスや同じインターフェイスを実装している別のクラスを利用したい場合、Bのメソッド(method())も変更する必要がある。

インターフェイスを利用し依存度を下げてみる
-----

```java
interface C {
    //何らかの抽象メソッド
}
```

```java
class A implements C {
    //何らかの処理
}
```

```java
class B {
    method() {
        C c = new A();
    }
}
```

実はこれでも依存度はあまり下がっていないらしい。

理由は**Aのコンストラクタに直接アクセスしている**ため。

ではどうする？
-----
インスタンスを生成する専用のクラス(工場)を作ればいい。

```java
public abstract class Product {
    public abstract void someMethod();
}
```

```java
public class ConcreteProduct extends Product {
    @Override
    public void someMethod() {
        //何かしらの処理
    }
}
```

```java
public abstract class Creater {
    protected abstract Product factoryMethod();
    public Product create() {
        return factoryMethod();
    }
}
```

```java
public class ConcreteCreater implements Creater {
    @Override
    protected Product factoryMethod() {
        //何かしらの処理
    }
}
```

抽象クラスであるCreaterクラスがインスタンス生成のインターフェイスを提供し、実際のインスタンス生成はサブクラスであるConcreteCreaterクラスで実装する。

Mainはこう

```java
public static void main(String[] args) {
    Creater c = new ConcreteCreater();
    Product p = c.create();
    p.someMethod();
}
```

利用したいメソッドを持つConcreteCreaterクラスの実装にまったく依存しないコードの出来上がり！

クラス図
-----
> ![クラス図](https://github.com/t-katsuren/design/blob/master/images/factory_method/640px-Factory_Method_UML_class_diagram.svg.png)

[Factory Method パターン -wikipedia](https://ja.wikipedia.org/wiki/Factory_Method_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

自分で考えてみた
-----

```java
public abstract class Rider {
    public abstract void kick();
}
```

```java
public class KamenRider extends Rider {
    private String name;
    KamenRider(String name) {
        this.name = name;
        System.out.println("仮面ライダー" + this.name + "誕生！");
    }
    @Override
    public void kick() {
        System.out.println(this.name + "キック！！！");
    }
    public String getName() {
        return this.name;
    }
}
```

```java
public abstract class RiderFactory {
    protected abstract Rider createRider(String name);
    public Rider create(String name) {
        return createRider(name);
    }
}
```

```java
public class KamenRiderFactory extends RiderFactory {
    @Override
    protected Rider createRider(String name) {
        return new KamenRider(name);
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        RiderFactory rf = new KamenRiderFactory();
        Rider no1 = rf.create("1号");
        Rider ghost = rf.create("ゴースト");
        Rider drive = rf.create("ドライブ");
        no1.kick();
        ghost.kick();
        drive.kick();
    }
}
```

実行結果
```
仮面ライダー1号誕生！
仮面ライダーゴースト誕生！
仮面ライダードライブ誕生！
1号キック！！！
ゴーストキック！！！
ドライブキック！！！
```

Point
-----
* ConcreteProductのコンストラクタはpublicにしない。いろんな所でnewできるとFactoryを作った意味がない。
* Creater⇔ConcreteCreaterの関係はTemplate Method パターンを利用する。