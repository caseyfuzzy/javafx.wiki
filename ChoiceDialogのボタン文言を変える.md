```
ChoiceDialog<String> choice = new ChoiceDialog<String>(choices.get(0), choices);  
for (Node n : choice.getDialogPane().getChildren()) {  
    if (!(n instanceof ButtonBar)) {  
        continue;  
    }  
    ButtonBar buttonBar = (ButtonBar) n;  
    for (Node buttons : buttonBar.getButtons()) {  
        // "javafx.scene.control.ButtonBar.ButtonData" らしい  
        Object object = buttons.getProperties().get(ButtonBar.ButtonData.class.getCanonicalName());  
        if (((ObjectProperty) object).getValue().equals(ButtonBar.ButtonData.CANCEL_CLOSE)) {  
            ((Button) buttons).setText("やっぱやめた！");  
        }  
    }  
}
```

ﾎﾝﾏｶｲﾅ

ObjectPropertyは総称型なんだけど、指定する型わかんなかったっす。  
そこまで頑張る気力もない

`ButtonBar.ButtonData.class.getName()` にしちゃうと、`javafx.scene.control.ButtonBar$ButtonData` とピリオドがドルマークになっちゃうのでダメです  
文字列で指定してもいいと思うけど、、パッケージ名はバージョンアップで変わることがあるので一応