# XamRibbonWindow サンプル

リボン付きのウィンドウ `XamRibbonWindow` を実装するサンプルです。
WPF 標準の `Window` の代わりに `XamRibbonWindow` を使い、その子要素に `RibbonWindowContentHost` を置いて、`Ribbon` プロパティに `XamRibbon` (Office2013 テーマ) を設定しています。
コードビハインドの `MainWindow` クラスも、継承元を `Window` から `XamRibbonWindow` に変更しています。

詳しい解説は、KB 記事「[XamRibbonWindow サンプル](https://kb.jp.infragistics.com/?p=704)」を参照してください。

## ポイント

- [MainWindow.xaml](XamRibbonWindow_CS/MainWindow.xaml): ルート要素を `igRibbon:XamRibbonWindow` にし、`RibbonWindowContentHost` 内の `XamRibbon` にアプリケーションメニュー (`ApplicationMenu2010`) とタブ (Home、Insert) を宣言しています。
- [MainWindow.xaml.cs](XamRibbonWindow_CS/MainWindow.xaml.cs): `MainWindow` クラスの継承元を `XamRibbonWindow` にしています。

## 実行方法

Visual Studio でソリューション `XamRibbonWindow_CS.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 19.1 のアセンブリ (`InfragisticsWPF4.Ribbon.v19.1` など) を参照しています。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
