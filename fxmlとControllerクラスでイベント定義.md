# 使うもの
- fxml　…画面IFを記述するxmlファイル
- Controllerクラス　…`javafx.fxml.Initializable`を実装したクラス

# 書き方
## fxml
SceneBuilderを使いつつ画面の見た目をちょちょいと整える

記述すること
1. ルートのコンポーネントの要素に、`fx:controller="コントローラクラスのパス（pkg込）"`
2. イベントが発生するコンポーネント（ボタンなど）の`fx:id`要素を定義
3. 発火タイミング＆呼び出しメソッド名の定義　例：`onMouseClicked="#click"`

fxmlを使うプロジェクトを新規作成すると1.は勝手にできる  
2,3. はSceneBuilderで編集可能

## Java
1. クラス作成  
`fx:controller`に書いたクラスを作成  
`javafx.fxml.Initializable`を実装  
必要なメソッドを適宜オーバーライド

2. コンポーネント定義  
上記で定義したコンポーネントをprivateフィールドで定義する  
（これがないとfxmlで「コントローラクラスにいないよ」という警告が出る。…）  
`@FXML`アノテーションをつけておくとグッド  

3. メソッド定義  
上記で定義した呼び出しメソッドを書く
これにも`@FXML`アノテーションをつけておく

  
# 例（マウスクリックイベントの場合）
上で説明した部分だけ  
他に必要なところは適宜補う

## fxml（一部）
```
<Scene xmlns="http://javafx.com/javafx/11.0.1" xmlns:fx="http://javafx.com/fxml/1" fx:controller="controllers.MainController">  
...
  <Button fx:id="button" onMouseClicked="#showStructure" />
...
</Scene>
```

## Javaコントローラクラス（一部）
```
@FXML  
private Button button;

@FXML　　
private void click(MouseEvent event) {  
  System.out.println("button click");  
}  
```
