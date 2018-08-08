# JavaScriptから使用可能なインターフェース



## 共通

```cs
// JavaScript関数に渡される引数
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
    string[] TextChannelIdStrings { get; } { get; } // Botが参加しているテキストチャンネルのIDの配列
    string VoiceChannelIdString { get; } // Botが参加しているボイスチャンネルのID
    string[] GetUserIdsInVoiceChannel(); // ボイスチャンネルに参加しているユーザーのIDの配列
    string GetUserName(string UserId); // ユーザー名を取得するメソッド
    string GetNickName(string UserId); // ユーザーのニックネームを取得するメソッド
                                       //（ニックネーム未設定の場合、ユーザー名が返される）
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



## SoundEffectプラグイン

```cs
// 戻り値の型
public class ReplaceResult {
    // 置換後の文字列。置換しない場合は元の文字列をそのまま指定する。
    public string Result { get; }
    
    // 鳴らす音声（複数可）。
    // 設定ファイルで names に指定した値を使って指定する。
    public string[] SoundNames { get; }
    
    // コンストラクタ
    public ReplaceResult(string Result, string[] SoundNames);
}
```
