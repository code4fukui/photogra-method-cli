Here is the Japanese translation of the provided English README markdown chunk:

# photogra-method-cli
The README in Japanese is here: [README.ja.md](README.ja.md)

macOSのための[photogra-method](https://github.com/code4fukui/photogra-method)のCLIバージョンです。

## 機能
- ビデオファイルを一連のJPEGイメージに変換します
- 一連のJPEGイメージから写真計測法を使って3Dモデルを生成します
- プレビュー、縮小、中間、フル、rawの様々な出力詳細レベルをサポートしています
- 特徴の感度やサンプルの順序を設定することができます

## 要件
- macOS
- ffmpeg (Homebrewや他のパッケージマネージャーを使ってインストール)
- Xcode

## 使用方法
1. リポジトリをクローンします:
   ```
   git clone https://github.com/code4fukui/photogra-method-cli.git
   ```
2. Xcodeプロジェクトを開いて、`photogra-method-cli`ターゲットをビルドします。
3. ターミナルから、ビデオファイルまたはJPEGイメージのフォルダへのパスを渡して、コンパイルされたアプリを実行します:
   ```
   ./photogra-method-cli /path/to/video.mp4
   ```
   または
   ```
   ./photogra-method-cli /path/to/images/folder
   ```
4. アプリはインプットを処理し、同じディレクトリにUSDZファイルを生成します。

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
