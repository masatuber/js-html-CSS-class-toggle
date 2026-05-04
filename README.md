# CSSクラストグル

# this.について

[Javascriptのthisを学ぼう！初心者でも理解しやすいthisの書き方を解説](https://www.rstone-jp.com/column/143931/)

```text
1. this の主な使い方と具体例thisの参照先は呼び出され方で決まります。メソッド内のthis (呼び出し元のオブジェクト)オブジェクトに所属する関数（メソッド）の中で使われると、そのオブジェクト自身を指します。const person = {
  name: "太郎",
  greet: function() {
    console.log(`こんにちは、私は${this.name}です。`);
  }
};
person.greet(); // 「こんにちは、私は太郎です。」
コードは注意してご使用ください。

コンストラクタ内のthis (新しく作られるインスタンス)new演算子でクラスやコンストラクタ関数から新しいインスタンス（オブジェクト）を作る際、そのインスタンス自身を指す。

単独の関数呼び出し (グローバルオブジェクト)オブジェクトなしで単独で関数が呼ばれた場合、thisはグローバルオブジェクト（ブラウザならwindow）を指します。

（厳格モード'use strict'ではundefined）。アロー関数内のthis (定義された場所)アロー関数には独自のthisがなく、定義された周囲のスコープ（親コンテキスト）のthisを継承します。

2. this の類語・関連キーワードコンテキスト (Context): thisが指し示すオブジェクトや範囲そのものを指す言葉。
レキシカルスコープ (Lexical Scope): アロー関数のように、関数が「どこで定義されたか」に基づいてthisが決まる方式。

bind() / call() / apply(): thisの参照先を明示的に強制（バインド）するメソッド。self / that: thisのバインドが変化するのを避けるため、コールバック関数内でvar self = this;のようにthisを保持するために使われる変数名（慣習）。

まとめ：thisでよくある混同「定義した場所」ではなく「実行した場所」で決まるのがJavaScriptの基本ルールです。オブジェクトのメソッドであっても、一度変数に代入して実行するとthisはオブジェクトを指さなくなります
```

# classListとは

特定の要素のクラス名を追加したり、削除したり、参照したりすることが出来る便利なプロパティです！

[【JavaScript】classListの使い方まとめ(add.remove.contains.toggle)](https://qiita.com/tomokichi_ruby/items/2460c5902d19b81cace5)

