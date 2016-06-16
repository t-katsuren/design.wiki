Prototype Pattern とは？
-----
> Prototype パターン（英: Prototype pattern、プロトタイプ・パターン）とは、ソフトウェア開発で用いられる、生成に関するデザインパターンの1つである。生成されるオブジェクトの種別がプロトタイプ（典型）的なインスタンスであるときに使用され、このプロトタイプを複製して新しいオブジェクトを生成する。

[Prototype パターン - wikipedia -](https://ja.wikipedia.org/wiki/Prototype_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

どゆこと？
-----
同種のインスタンスが大量に必要な時などに毎回 "new" するのではなく、プロトタイプクラスを作成し、そのインスタンスから新しいオブジェクトを複製するパターン。また作成したプロトタイプを保持および複製するクラスを作成すると便利:point_up:

クラス図
-----
> ![クラス図](https://github.com/t-katsuren/design/blob/master/images/prototype/220px-Prototype_UML_class_diagram.svg.png)

[Java言語で学ぶ デザインパターン入門](https://www.amazon.co.jp/%E5%A2%97%E8%A3%9C%E6%94%B9%E8%A8%82%E7%89%88Java%E8%A8%80%E8%AA%9E%E3%81%A7%E5%AD%A6%E3%81%B6%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3%E5%85%A5%E9%96%80-%E7%B5%90%E5%9F%8E-%E6%B5%A9/dp/4797327030/ref=sr_1_1?ie=UTF8&qid=1465544729&sr=8-1&keywords=java%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

sample
-----
```java
public interface Product extends Cloneable {
    public Product createClone();
}
```
```java
public class ConcreteProduct implements Product {
    //フィールド
    //コンストラクタ
    @Override
    public Product createClone() {
        Product p = null;
        try {
            p = (Product)clone();
        } catch(CloneNotSupportedException e) {
            e.printStackTrace();
        }
        return p;
    }
}
```
```java
public class Manager {
    //プロトタイプを保存するフィールド
    private Map<String, Product> showcase = new HashMap<>();
    //プロトタイプを登録するメソッド
    public void register(String name, Product proto) {
        showcase.put(name, proto);
    }
    //プロトタイプを取得するメソッド
    public Product create(String protoName) {
        Product p = showcase.get(protoName);
        return p.createClone();
    }
}
```
```java
public class Main {
    public static void main(String[] args) {
        Manager manager = new Manager();
        ConcreteProduct concreteProduct = new ConcreteProduct();
        manager.register("concreteProduct", concreteProduct);

        Product p1 = manager.create("concreteProduct");
        Product p2 = manager.create("concreteProduct");
                           ・
                           ・
                           ・
    }
}
```

points
-----
* インスタンスのコピーを行う機構としてclone() メソッドが用意されている。これはjava.jang.Objectクラスで定義されている。
* コピー対象となるクラスは直接、間接問わずjava.lang.Cloneableインターフェイスを実装する必要がある。
* もしコピー対象のクラスがCloneableインターフェイスを実装していなかった場合、clone() メソッドを呼び出すと例外CloneNotSupportedExceptionが発生する。
* Cloneableインターフェイスの実態はからっぽ。マーカーインターフェイスである。
* sampleのMainクラスでp1, p2･･･オブジェクトの生成する所が一見、何回も "new" しているのと変わらないじゃ？と思ってしまうが、"new" する際のプロセスが長い処理だった場合などはこのパターンを利用した方がいい。長い処理が"new ConcreteProduct()"の一回ですむ為。
* sampleではcreateClone() メソッドをConcreteCloneクラス内で実装したが、Productインターフェイスを抽象クラスにし、その中で実装してもOK。Productクラスを継承するサブクラスが多い場合に有効。

challenge
-----
none