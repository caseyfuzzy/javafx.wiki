`build.fxbuild`からexeファイル作る選択肢はあるんだが、これでパッケージングできたりしないだろうか
# build.fxbuildを編集
必要事項を記入。

`Application class` にはエンドポイントのクラスを  
`Package Format` はexeを選んでおく

Generate何某を押してbuild.xmlを生成  
runしてもいいけど失敗する
#build.xmlを編集
ビルドディレクトリ（デフォルトだとbuild）にbuild.xmlができてるので編集

いつもの依存ライブラリ`javafx.base;javafx.controls;javafx.fxml;javafx.graphics;`を加える…んだが、どこに書けばいいんだろう？？
