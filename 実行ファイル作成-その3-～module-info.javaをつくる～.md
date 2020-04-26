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


# 遭遇するエラー
## Eclipseで実行すると、moduleが分からん的なことをいわれる
**Eclipseでは、プロジェクト名とモジュール名を同じにする**
## 間接参照コンパイルエラー
.classpath見るとわかるけど、↑のmodule-infoで使用宣言したライブラリはクラスパスからは外れる

なもんで、`requires`が中途半端だと、間接参照エラーが出てコンパイルできない

依存関係を調べるには、例の`jdeps`コマンドで。
## privateなマウスイベント関数が読めない
> Unable to make (メソッド) accessible: module (モジュール) does not "opens (パッケージ)" to module javafx.fxml

モジュールにするとリフレクションが無効になるらしい  
`@FXML`の意味がなくなる…

画面ソースのパッケージを公開する  
module-info.javaに、`opens 画面Controllerのあるパッケージ`を追加
