Template Method Pattern とは？
-----
> Template Method パターン（テンプレート・メソッド・パターン）とは、GoF(Gang of Four; 4人のギャングたち)によって定義されたデザインパターンの1つである。「振る舞いに関するパターン」に属する。Template Method パターンの目的は、ある処理のおおまかなアルゴリズムをあらかじめ決めておいて、そのアルゴリズムの具体的な設計をサブクラスに任せることである。そのため、システムのフレームワークを構築するための手段としてよく活用される。

[Template Method パターン -wikipedia](https://ja.wikipedia.org/wiki/Template_Method_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

どゆこと？
-----
処理の骨組みをAbstractClass(抽象クラス)に記述し、具体的な処理はConcreteClass(具象クラス)で実装する。

```java
public abstract class AbstractClass {
    public final void templateMethod() {
        //処理の骨組み
        methodA();
        methodB();
    }
    protected abstract void methodA();
    protected abstract void methodB();
}
```

```java
public class ConcreteClass extends AbstractClass {
    @Override
    protected void methodA() {
        //具体的な処理
    }
    @Override
    protected void methodB() {
        //具体的な処理
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        AbstractClass a = new ConcreteClass();
        a.templateMethod();
    }
}
```

AbstractClassの抽象メソッド(methodA(), methodB())では具体的な処理はわからず、サブクラスであるConcreteClassまで行かなければ実際の処理は決まらない。しかし、抽象クラスで処理の骨組みを形作れば実際の処理はどうあれ常に決まった処理の流れを提供する事が出来る。

クラス図
-----
> ![クラス図](https://github.com/t-katsuren/design/blob/master/images/template_method/640px-Template_Method_UML_class_diagram.svg.png)

[Template Method パターン -wikipedia](https://ja.wikipedia.org/wiki/Template_Method_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

Point
-----
* templateMethodがfinal宣言をしている理由は処理の骨組みを変更されないようオーバーライドを禁止する為。
* AbstractClassで定義されている抽象メソッドの可視性がprotectedなのは、このメソッドがAbstractClass#templateMethod()内でのみ使用されることを想定しているから。
* どの処理をスーパークラスにおき、どの処理をサブクラスにおくかは設計者次第。