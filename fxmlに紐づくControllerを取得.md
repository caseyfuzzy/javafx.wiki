`fx:controller`に指定されてるクラスを取得する

    FXMLLoader fxmlLoader = new FXMLLoader(getClass().getResource("Screen.fxml"));
    fxmlLoader.load(); // 生成されるSceneは好きに使いたまえ
    // Controllerクラス取得
    ScreenController controller = (ScreenController) fxmlLoader.getController();

load()を先に呼ぶこと。
