## Homebrewのインストール
1. 確認（すでにインストールされていれば最新版に更新して終わり）
```
$ brew -v
$ brew update
```

1. Xcodeをインストール
App storeから[Xcode](https://geo.itunes.apple.com/jp/app/xcode/id497799835?mt=12)をインストール

1. コマンドライン・デベロッパーツールをインストール
ポップアップが出るのでインストール
```
$ xcode-select --install
```

1. Homebrewをインストール（コマンドは[公式](https://brew.sh/index_ja.html)からコピー）
```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

1. 確認コマンド
```
$ brew doctor
```
