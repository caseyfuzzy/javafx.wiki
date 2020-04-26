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

**Eclipseでは、プロジェクト名とモジュール名を同じにする**

# モジュールパスとクラスパス
.classpath見るとわかるけど、↑のmodule-infoで使用宣言したライブラリはクラスパスからは外れる

なもんで、`requires`が中途半端だと、間接参照エラーが出てコンパイルできない

依存関係を調べるには、例の`jdeps`コマンドで。