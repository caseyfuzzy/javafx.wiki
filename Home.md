# JavaFX覚書

## 構築する環境

Java14+Eclipse2020-03+OpenJFK

構築時(2020/04/13)最新

はっきりいってめっちゃ面倒くさい

バンドル時代のJava8が使えるならそっちのほうがいい

EclipseじゃなくIntelliJとかならもっと楽なのかもしれない（伝聞）

## インストール（ダウンロード＆解凍）
### 何はなくともJavaとEclipse
* Java JDK14
* Eclipse IDE for Java Developers (ver. 2020-03 (4.15.0))
今回はWeb開発じゃないのでこっちにした
* OpenJFK
javafxのsdkとjmodsがあるけど違いがわからん。sdk必須は確実だけどjmodsってなんだ？とりあえず両方DLして任意の場所に解凍

### 開発用ツール
* Eclipseのfx開発プラグイン
新規ソフトウェアのインストールから

http://download.eclipse.org/efxclipse/updates-released/1.0.0/site

e(fx)clipse をえらぶ ←singleのほうはこれを1個1個ばらしたやつ…なのか？と勝手に想像している

インストール後再起動しないとメニュー出てこなかった　ような？？

* SceneBuilder
入れてみたけど文字化けするwww（未解決）

## JavaFXでの開発設定
これがすげえ面倒くさい
### 作成編
前提条件：Java, Eclipse, JavaFX, Eclipseのプラグインのインストールが済んでいること
1. JavaFXのプロジェクトを作成　→javafx.*パッケージのCEが出る
2. ビルドパスにJFKのjdk/bin/*.jarを追加　→リビルドでCE解消

ついでに
3. 設定＞JavaFXに、SceneBuilderのパスを指定するところがある　これをやっておくと画面ソース(xml)をSceneBuilderで開けるようになる　…が、文字化けする（未解決）
### 実行編
1. VM引数（実行引数じゃないよ）に以下を追加

`--module-path=[javafx-sdk]/lib`

`--add-modules=javafx.controls,javafx.fxml`

モジュールのほう、`javafx.fxml`はそれを使ってる場合　ってことは他にモジュールを使うことになったら追加しないといけない予感・・・

環境変数に`PATH=[javafx-sdk]/bin`を入れるという情報も見たけどなくても動いた　binじゃなくてlibっていう説も見たけどワカリマセン