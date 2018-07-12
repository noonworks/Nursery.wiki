# 翻訳について

（開発者・翻訳者向けの情報です。）



## 1. gettext

Nurseryは[NGettext](https://github.com/neris/NGettext)を使用しています。これは[Gnu gettext](https://www.gnu.org/software/gettext/)のC#向け実装です。

gettextをご存知の方は、好きなツールでpoファイルを編集し、moファイルを以下のディレクトリに配置してください。

```
locale\(CULTURE)\LC_MESSAGES
```

ファイル名は`locale\ja_JP\LC_MESSAGES`を参考にしてください。



## 2. より詳しい解説

ここでは、日本語（`ja_JP`）の翻訳ファイルを差し替える手順を解説します。

### 2-1. Poeditのインストール

poファイルを編集するためのツールとして、[Poedit](https://poedit.net/)をインストールします。無償版でかまいません。（その他のエディタを使用してもかまいません。）

### 2-2. poファイルのダウンロード

poファイルは[Nurseryのソースコード](https://github.com/noonworks/Nursery)の`locale`ディレクトリにあります。cloneするかzipをダウンロードして解凍してください。

### 2-3. poファイルの編集

1. `BasicPlugins.ja_JP.po`をダブルクリックして開きます。
2. 英語と日本語の対応表が表示されます。
3. 画面の右側のサイドバーに「翻訳者への注記」が表示されます。（サイドバーが表示されていない場合は、右上の「サイドバーを表示・非表示にする」ボタンを押して表示します。）
4. 「翻訳者への注記」が「Bot Message」で始まる項目が、BotがDiscordに発言するメッセージです。
   * Bot Message : BotがDiscordに発言するメッセージ。
   * Bot-Help Message : helpコマンドで表示されるメッセージ。
   * Log Message : ログに出力されるメッセージ。
   * DebugLog Message : デバッグログに出力されるメッセージ。
5. 「翻訳者への注記」が「Bot Message」で始まる項目を選択し、最下部の「翻訳」を編集します。
6. 編集し終わったら「保存」ボタンをクリックします。

### 2-4. moファイルのコピー

1. `locale\ja_JP\LC_MESSAGES`内にある`BasicPlugins.mo`の名前を`BasicPlugins.mo.bak`などに変更します。
2. `BasicPlugins.ja_JP.po`と同じフォルダに`BasicPlugins.ja_JP.mo`が生成されているのを確認します。
3. `BasicPlugins.ja_JP.mo`の名前を`BasicPlugins.mo`に変更します。
4. 新しい`BasicPlugins.mo`を`locale\ja_JP\LC_MESSAGES`にコピーします。
5. Nursery.exeの次回起動時から、設定が反映されます。

### 2-5. 他のファイルについて

同様にして、他のmoファイルも差し替えます。ただし、`Nursery.mo`にはBot Messageの項目がないので、変更しなくてもかまいません。
