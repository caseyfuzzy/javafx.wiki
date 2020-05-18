# 用意されてるダイアログクラス
jsでいうところの`alert`, `confirm`のようなちょっとしたダイアログ画面には以下のクラスがある

- Alert
- ChoiceDialog
- TextInputDialog

`ChoiceDialog`, `TextInputDialog` は、名前の通り`Dialog`クラスを継承している。

# Alert
引数を変えることで、以下のバリエーションが可能
- ボタンの数を1～3にする（確認ボタンのみ、yes/no、yes/no/cancel）
- アイコンを表示する（information, warning, erro）
# ChoiceDialog
プルダウン＆確定ボタンを表示
# TextInputDialog
テキストボックス＆確定ボタンを表示