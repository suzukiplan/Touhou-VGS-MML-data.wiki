# 必要なもの
- パソコン（Mac, Linux, Windows）
- Mac推奨（私が基本Macでしか確認していないので）

# 簡単な環境構築手順
__Mac or Linux限定__ ですが gist で簡単に環境構築できるシェルを公開しています。
https://gist.github.com/suzukiplan/ce6126d5344dd9a46e56

# 前準備
VGS本体のセットアップが必要です
- [Macでのセットアップ方法](https://github.com/suzukiplan/vgs2/blob/master/README-MacOSX.md)
- [Linuxでのセットアップ方法](https://github.com/suzukiplan/vgs2/blob/master/README-Linux.md)
- [Windowsでのセットアップ方法](https://github.com/suzukiplan/vgs2/blob/master/README-Windows.md)

# リポジトリの取得
適当なディレクトリで `git clone` してください。
```
$ cd ~
$ git clone git@github.com:suzukiplan/Touhou-VGS-MML-data.git
```

# mmlファイルのコンパイル＆演奏
- VGSのmmlファイルは `vgs2mml` コマンドでBGMファイルに変換（コンパイル）する必要があります。
- BGMファイルは `vgs2play` コマンドで演奏できます。
```
$ cd ~/Touhou-VGS-MML-data
$ vgs2mml BSLOT000.mml BSLOT000.BGM
$ vgs2play BSLOT000.BGM
```
