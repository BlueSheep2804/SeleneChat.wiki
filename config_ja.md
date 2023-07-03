# config.yml

### convertMode
対応サーバー: すべて  
可能な値: `none|hiragana|ime`

チャットメッセージの日本語変換モードを指定します。
|値|説明|
|:-:|:-:|
|none|変換を一切行わない|
|hiragana|ひらがなに変換します|
|ime|Google日本語入力のAPIを使用して変換します|


### shouldSendPluginMessage
対応サーバー: Spigot  
可能な値: `Boolean`

PluginMessageを使用してSeleneChatを実行しているプロキシサーバー(Bungeecord,Velocity)にメッセージ内容を送るかどうか。


### useSeleneChatFormat
対応サーバー: Spigot  
可能な値: `Boolean`

Minecraft標準のメッセージ形式で送信するか、SeleneChat独自のフォーマットで送信するかを選びます。  
`true`だとSeleneChatのフォーマットを使用します。


### shouldReceivePluginMessage
対応サーバー: Bungeecord, Velocity  
可能な値: `Boolean`

SeleneChatを実行しているSpigotサーバーからPluginMessageを受け取るかどうか。


### shouldShowServerName
対応サーバー: Bungeecord, Velocity  
可能な値: `Boolean`



### chatFormat
対応サーバー: すべて  
可能な値: `String`

チャットのフォーマットを指定します。  
MiniMessageのタグを使うことができます。  
https://docs.advntr.dev/minimessage/format.html
|タグ|説明|例|
|:-:|:-:|:-:|
|`<sender>`|発言者のディスプレイネーム|`<sender>`|
|`<server:[prefix]:[suffix]>`|発言者がいるサーバー名<br>`[prefix]`,`[suffix]`に接頭辞、接尾辞を付け足せます|`<server: (:)>`|
|`<date>`|送信された日付|`<date>`|
|`<time>`|送信された時刻|`<time>`|
|`<message>`|メッセージ本文<br>メッセージ部分のフォーマットは[chatFormatMessage](#chatFormatMessage)で指定する|`<message>`|


### chatFormatMessage
対応サーバー: すべて  
可能な値: `String`

チャットのメッセージのフォーマットを指定します。  
MiniMessageのタグを使うことができます。  
https://docs.advntr.dev/minimessage/format.html
|タグ|説明|例|
|:-:|:-:|:-:|
|`<message>`|メッセージ本文|`<message>`|
|`<jp:[prefix]:[suffix]>`|日本語化されたメッセージ<br>`[prefix]`,`[suffix]`に接頭辞、接尾辞を付け足せます|`<jp: (:)>`|


### chatFormatPrivateMessage
対応サーバー: すべて  
可能な値: `String`

プライベートメッセージのフォーマットを指定します。  
MiniMessageのタグを使うことができます。  
https://docs.advntr.dev/minimessage/format.html
|タグ|説明|例|
|:-:|:-:|:-:|
|`<sender>`|送信者のディスプレイネーム|`<sender>`|
|`<senderserver:[prefix]:[suffix]>`|発言者がいるサーバー名<br>`[prefix]`,`[suffix]`に接頭辞、接尾辞を付け足せます|`<senderserver:@:>`|
|`<receiver>`|受信者のディスプレイネーム|`<receiver>`|
|`<receiverserver:[prefix]:[suffix]>`|受信者がいるサーバー名<br>`[prefix]`,`[suffix]`に接頭辞、接尾辞を付け足せます|`<receiverserver:@:>`|
|`<date>`|送信された日付|`<date>`|
|`<time>`|送信された時刻|`<time>`|
|`<message>`|メッセージ本文<br>メッセージ部分のフォーマットは[chatFormatMessage](#chatFormatMessage)で指定する|`<message>`|


### dateFormat
対応サーバー: すべて  
可能な値: `String`

チャットで表示される日付のフォーマットを指定します。


### timeFormat
対応サーバー: すべて  
可能な値: `String`

チャットで表示される時刻のフォーマットを指定します。
