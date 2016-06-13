Adapter Pattern とは？
-----
> Adapter パターン（アダプター・パターン）とは、GoF(Gang of Four; 4人のギャングたち)によって定義されたデザインパターンの1つである。Adapter パターンを用いると、既存のクラスに対して修正を加えることなく、インタフェースを変更することができる。Adapter パターンを実現するための手法として継承を利用した手法と委譲を利用した手法が存在する。

[Adapter パターン -wikipedia](https://ja.wikipedia.org/wiki/Adapter_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

継承を利用したAdapter
-----
継承を利用したAdapterは、利用したいクラスのサブクラスを作成し、そのサブクラスに対して必要なインタフェースを実装することで実現される。

例えばAdapteeクラスとTargetインターフェイスが次のように実装されていたとする

```java
public class Adaptee {
    public void oldMethod() {
        //何かしらの処理
    }
}
```

```java
public interface Target {
    public void requiredMethod();
}
```

AdapteeクラスがTargetインターフェイスのrequiredMethodを利用したい場合、Adapteeクラスを変更する事なく実現する為にAdapteeクラスのサブクラスを作成し、Targetインターフェイスを実装する。

```java
public class Adapter extends Adaptee implements Target {
    @Override
    public void requiredMethod() {
        oldMethod(); //とりあえずoldMethodで実装
    }
}
```

利用したいメソッドを持つクラスを拡張し、利用したいメソッドを定義するインタフェースを実装する Adapter を間に挟むことで、両者のインタフェースの違いを吸収している。

クラス図
-----
> ![クラス図](https://github.com/t-katsuren/design/blob/master/images/adapter/640px-Adapter_using_inheritance_UML_class_diagram.svg.png)

[Adapter パターン -wikipedia](https://ja.wikipedia.org/wiki/Adapter_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

委譲を利用したAdapter
-----
委譲を利用したAdapterは、利用したいクラスのインスタンスを生成し、そのインスタンスを他クラスから利用することで実現される。

```java
public class Adapter implements Target {
    private Adaptee adaptee;
    public Adapter() {
        this.adaptee = new Adaptee();
    }
    @Override
    public void requiredMethod() {
        this.adaptee.oldMethod();
    }
}
```

Adapteeクラスがfinalで宣言されている(extends出来ない)場合や、Targetインターフェイスがインターフェイスでなく抽象クラスだった(implements出来ない)場合にはこのパターンを使う。

クラス図
-----
> ![クラス図](https://github.com/t-katsuren/design/blob/master/images/adapter/640px-Adapter_using_delegation_UML_class_diagram.svg.png)

[Adapter パターン -wikipedia](https://ja.wikipedia.org/wiki/Adapter_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

challenge
-----
none