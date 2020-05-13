Paneみたいに直接`getChildren().add()`はできない

ScrollPane -> Pane -> Buttonとか　ってしないといけない

    Pane pane = new Pane();
    pane.getChildren().addAll(nodes);
    scPane.setContent(pane);