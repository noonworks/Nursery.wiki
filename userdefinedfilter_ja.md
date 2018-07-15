# UserDefinedFilterプラグイン

UserDefinedFilterプラグインは、ユーザーが自分でパターンを定義して文字の置換を行えるプラグインです。



## 1. プラグインの有効化

標準で有効化されています。特に操作は必要ありません。



## 2. ユーザー定義フィルタのサンプルを試す

### 2-1. ユーザー定義フィルタのサンプル

標準で、サンプルとして1つのユーザー定義フィルタがインストールされています。このサンプルは「放送禁止用語サンプル」という文字列に反応します。

Nurseryを起動し、ボイスチャンネルに入室させてから、以下のテキストを読み上げさせてみてください。

```
これは放送禁止用語サンプルです。
```

「放送禁止用語サンプル」の部分が変換されて読み上げられます。

### 2-2. サンプルの解説

サンプルのファイルは`filters\housou_kinshi_sample.json`です。

```json
{
  "type": "string",
  "pattern": "放送禁止用語サンプル",
  "replace_to": "音程(200)ﾎﾆｬﾆｬﾆｬﾆｬﾆｬﾆｬ音程(100)"
}
```

この設定で、メッセージ内の「放送禁止用語サンプル」という文字列を「音程(200)ﾎﾆｬﾆｬﾆｬﾆｬﾆｬﾆｬ音程(100)」に変換しています。「音程(200)」と「音程(100)」は棒読みちゃんのコマンドです。

### 2-3. 新しいユーザー定義フィルタを追加する

サンプルと同様に、「テスト」という文字列を変換するユーザー定義フィルタを追加してみます。

1. サンプルの`filters\housou_kinshi_sample.json`をコピーして`filters\test.json`を作成します。
2. `filters\test.json`をメモ帳などで開きます。
3. 以下のように編集します。
   ```json
    {
      "type": "string",
      "pattern": "テスト",
      "replace_to": "h)変換された文字列y)"
    }
   ```
4. 上書き保存してメモ帳を閉じます。
5. Nurseryをボイスチャンネルに入室させた状態で、以下のコマンドを使ってユーザー定義フィルタを再読み込みします。（※bot名は各自で読み替えてください。）
   ```
   @nursery-bot udfreload
   ```
6. 新しいユーザー定義フィルタ設定が反映されているか確認します。
   ```
   これはテストです。
   ```



## 3. コマンド

### 3-1. `@nursery-bot udfreload`

ユーザー定義フィルタを再読み込みするコマンドです。

通常、ユーザー定義フィルタはNursery起動時に自動で読み込まれるので、このコマンドを使用する必要はありません。ただし、Nursery起動中に設定を変更した場合、変更した分は自動で再読み込みされません。その場合にこのコマンドを使って再読み込みします。



## 4. ユーザー定義フィルタ全体の設定

`filters\filters.json`は、ユーザー定義フィルタ全体の設定です。

```json
{
  "filters": [
    "*"
  ],
  "disabled": [
  ]
}
```

* `filters` : 適用するユーザー定義フィルタのリストです。
* `disabled` : 無効化するユーザー定義フィルタのリストです。

### 4-1. `filters`

* 適用するユーザー定義フィルタのリストを記述します。
* ユーザー定義フィルタは、ここに書かれた順番で適用されます。
* `"*"`は特殊なパターンで、「すべてのユーザー定義フィルタ」を意味します。

```json
{
  "filters": [
    "ichiban",
    "niban",
    "*",
    "ushiro_kara_niban",
    "ichiban_ushiro"
  ]
}
```

上の例では、以下の順番でユーザー定義フィルタが適用されます。

1. `ichiban.json`
2. `niban.json`
3. 1,2,4,5以外のすべてのユーザー定義フィルタ（順番は気にしない）
4. `ushiro_kara_niban.json`
5. `ichiban_ushiro.json`


### 4-2. `disabled`

* 無効化するユーザー定義フィルタのリストを記述します。
* 無効化されたユーザー定義フィルタは、`filters`に指定してあっても、実行されません。（`disabled`の設定が優先されます。）



## 5. ユーザー定義フィルタ設定詳細

* 設定ファイルはJSON形式です。
* 必要に応じて `"` や `\` などはJSON形式のエスケープをしてください。
* フィルタのタイプには以下の3種類があります。
  * stringタイプ
  * regexタイプ
  * functionタイプ

### 5-1. stringタイプ

文字列で指定するユーザー定義フィルタ設定です。

```json
{
  "type": "string",
  "pattern": "pattern-string",
  "replace_to": "replace-string"
}
```

* `type` : `"string"` を指定します。
* `pattern` : 置換する文字列を指定します。
* `replace_to` : `pattern`にマッチした文字列を、ここで指定した文字列に置き換えて読み上げます。`""`を指定すると文字の削除になります。

### 5-2. regexタイプ（上級者向け）

正規表現で指定するユーザー定義フィルタ設定です。

```json
{
  "type": "regex",
  "pattern": "regex-string",
  "replace_to": "replace-string"
}
```

* `type` : `"regex"` を指定します。
* `pattern` : 置換する正規表現を指定します。例えば、`/[0-9]/`にマッチさせたい場合は`[0-9]`と記述します。使用できる正規表現は[.NET の正規表現](https://docs.microsoft.com/ja-jp/dotnet/standard/base-types/regular-expressions)に準拠します。
* `replace_to` : `pattern`にマッチした文字列を、ここで指定した文字列に置き換えて読み上げます。`""`を指定すると文字の削除になります。

### 5-3. functionタイプ（上級者向け）

JavaScriptの関数で指定するユーザー定義フィルタ設定です。

```json
{
  "type": "function",
  "pattern": "function-string",
  "function_name": "function-name"
}
```

* `type` : `"function"` を指定します。
* `pattern` : JavaScriptコードを文字列で指定します。エスケープを忘れないよう注意してください。関数の仕様は後述します。
* `function_name` : 関数名を文字列で指定します。`pattern`で指定したJavaScriptコードのうち、ここで指定した関数が呼ばれます。

```js
function function_name(obj) {
  // ...
  return "some_text";
}
```

* 関数は、IJSArgument型の引数1つを受け取り、String型の結果を返します。
* nullを返すと「マッチしなかった」扱いとなります。

```cs
// 引数
public interface IJSArgument {
    IBot Bot { get; } // Botの情報
    IMessage Message { get; } // メッセージの情報
    IJSArgumentUser Author { get; } // 投稿者の情報
    string[] MentionedUsers { get; } // このメッセージでメンションされているユーザーのIDの配列
    string GuildId { get; } // ギルド（サーバー）のID
    string ChannelId { get; } // テキストチャンネルのID
}

// Botの情報
public interface IBot {
    string IdString { get; } // BotのID
    string Nickname { get; } // Botのニックネーム
    string Username { get; } // Botのユーザーネーム
    string[] RoleIdStrings { get; } // Botが所属している役割のIDの配列
}

// Discordに投稿されたメッセージ
public interface IMessage {
    Discord.WebSocket.SocketMessage Original { get; } // Discord.Netの型。元のメッセージ。
    string Content { get; set; } // メッセージ文字列。他のプラグインで変換されている可能性がある。
    List<string> AppliedPlugins { get; } // 今までにこのメッセージに適用されたプラグインの一覧。
}

// ユーザーの情報
public interface IUser {
    string Id { get; } // ID
    string Nickname { get; } // ニックネーム
    string Username { get; } // ユーザーネーム
    string[] RoleIds { get; } // 所属している役割のIDの配列
}
```

* JavaScript関数の例

```js
// 田中さんと山田さんに対する「寝なさい」「寝ろ」といった文章を含むメッセージを、ロボットの声で再生するよう変換する関数
function nenasai(obj) {
  if (/((田中)|(山田)).*[ね寝](ろ|(なさい))/.test(obj.Message.Content)) {
    return '-- g)エコー)' + obj.Message.Content
  }
  return null;
}
```



## 6. プラグインの無効化

1. `plugins\plugins.json`をメモ帳などで開きます。
2. `Nursery.UserDefinedFilterPlugin.`で始まる行を削除します。
3. 上書き保存してメモ帳を閉じます。
4. 次回の起動時から、UserDefinedFilterプラグインが無効になります。
