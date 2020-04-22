# 使うもの
- fxml　…画面IFを記述するxmlファイル
- Controllerクラス　…`javafx.fxml.Initializable`を実装したクラス

# 書き方
## fxml
SceneBuilderを使いつつ画面の見た目をちょちょいと整える

記述すること
1. ルートのコンポーネントの要素に、`fx:controller="コントローラクラスのパス"`
2. イベントが発生するコンポーネント（ボタンなど）の`fx:id`要素を定義
3. 発火タイミング＆呼び出しメソッド名の定義　例：`onMouseClicked="#click"`

fxmlを使うプロジェクトを新規作成すると1.は勝手にできる  
2,3. はSceneBuilderで編集可能

## Java

`fx:controller`に書いた