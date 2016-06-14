Singleton Pattern とは？
-----
> Singleton パターン（シングルトン・パターン）とは、オブジェクト指向のコンピュータプログラムにおける、デザインパターンの1つである。GoF(Gang of Four; 4人のギャングたち)によって定義された。Singleton パターンを用いると、そのクラスのインスタンスが1つしか生成されないことを保証することができる。ロケールやLook&Feelなど、絶対にアプリケーション全体で統一しなければならない仕組みの実装に使用される。

[Singleton パターン - wikipedia -](https://ja.wikipedia.org/wiki/Singleton_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

クラス図
-----
> ![クラス図](https://github.com/t-katsuren/design/blob/master/images/singleton/220px-Singleton_UML_class_diagram.svg.png)

サンプル
-----

```java
public class Singleton {
    private static Singleton singleton = new Singleton();
    private Singleton(){}
    public static Singleton getInstance() {
        return singleton;
    }
}
```

Point
-----
* singleton フィールドはstaticで宣言。インスタンスフィールドだと "new" した時に無限ループ。
* コンストラクタは必ずprivate で宣言。他から "new" させない。インスタンスは必ず一つを保障。
* getInstance メソッド内で "new" する場合は必ず "synchronized" をつける。※1

※1 サンプル
```java
public class Singleton {
    private static Singleton singleton = null;
    private Singleton(){}
    public static synchronized Singleton getInstance() {
        if(singleton == null) {
            singleton = new Singleton();
        }
        return singleton;
    }
}
```

challenge
-----
* インスタンスを複数個(例えば3個)のみ限定し生成する事も可能。