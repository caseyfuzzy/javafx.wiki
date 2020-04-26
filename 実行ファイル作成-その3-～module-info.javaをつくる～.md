# module-info.javaを定義してモジュールにする

```
module 任意のモジュール名 {
	exports 作ったパッケージ

	requires javafx.base;
	requires javafx.controls;
	requires javafx.fxml;
	requires javafx.graphics;
}
```

モジュール名は小文字始まりが慣例らしいです

# モジュールパスとクラスパス
.classpath見るとわかるけど、↑のmodule-infoで使用宣言したライブラリはクラスパスからは外れる

なもんで、requiresが中途半端だと、間接参照エラーが出てコンパイルできない
