Iterator Pattern とは？
-----
> Iterator パターン（イテレータ・パターン）とは、GoF（Gang of Four; 4人のギャングたち）によって定義されたデザインパターンの1つである。コンテナオブジェクトの要素を列挙する手段を独立させることによって、コンテナの内部仕様に依存しない反復子を提供することを目的とする。

[Iterator パターン -wikipedia](https://ja.wikipedia.org/wiki/Iterator_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

どゆこと？
-----
ある集合体の要素を取得したい場合、例えばこう書く

```java
AggregationList list = new AggregationList(); //AggregationList：集合体

list.addMethod(AggregationA);
list.addMethod(AggregationB);
list.addMethod(AggregationC);

for(int i = 0; i < list.sizeMethod(); i++) {
    System.out.println(list.getMethod(i));
}
```

しかしこれだとAggregationListクラスの実装(sizeMethod() やgetMethod() )に依存する。  
AggregationListクラスに変更があった場合、上記コードへも影響が及ぶ。

ではどうするの？
-----
Aggregate インターフェイスとIterator インターフェイスを導入する。

* Aggregate Interface  
集合体を操作する為のオブジェクトを提供するインターフェイス。  
Iterator インタフェースの実装クラスを返すiterator() というメソッドを定義している。
* Iterator Interface  
集合体を操作する為に必要なメソッドを提供するインターフェイス。  
次の要素が存在するか判定するhasNext() メソッドと、  
現在注目している要素を取り出すnext() メソッドを定義している。

クラス図
-----
> ![クラス図](https://github.com/t-katsuren/design/blob/master/images/iterator/640px-Iterator_UML_class_diagram.svg.png)

[Iterator パターン -wikipedia](https://ja.wikipedia.org/wiki/Iterator_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)

先ほどのコードはこうなる
-----
```java
AggregationList list = new AggregationList(); //AggregationList：集合体

list.addMethod(objectA);
list.addMethod(objectB);
list.addMethod(objectC);

Iterator it = list.iterate();

while(it.hasNext()) {
    Aggregation agr = (Aggregation)it.next();
    System.out.println(agr);
}
```

これでAggregationListクラスの実装に依存しなくなった！(while文のとこ)  
※AggregationListIteratorクラスも忘れずに！

challenge
-----
順方向へのスキャンはわかったけど

* 最後尾から開始して逆方向に進む場合
* 順方向にも逆方向にも行く場合
* 番号を指定していきなりそこへジャンプする場合

なんかはどうするの？