```
ChoiceDialog<String> choice = new ChoiceDialog<String>(choices.get(0), choices);  
for (Node n : choice.getDialogPane().getChildren()) {  
	if (!(n instanceof ButtonBar)) {  
		continue;  
	}  
	ButtonBar buttonBar = (ButtonBar) n;  
	for (Node buttons : buttonBar.getButtons()) {  
		Object object = buttons.getProperties().get("javafx.scene.control.ButtonBar.ButtonData");  
		if (((ObjectProperty) object).getValue().equals(ButtonBar.ButtonData.CANCEL_CLOSE)) {  
			((Button) buttons).setText("やっぱやめた！");  
		}  
	}  
}
```

ﾎﾝﾏｶｲﾅ