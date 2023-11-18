# インターフェース構成
```mermaid
classDiagram
direction LR
class IStartEnd
<<Interface>> IStartEnd
IStartEnd: StartAsync()
IStartEnd: EndAsync()

class IBotManager
<<Interface>> IBotManager
IBotManager: Bots
IBotManager: TryGetBot(id)
IStartEnd <|.. IBotManager

class IBot
<<Interface>> IBot
IBot: Id
IBot: Name
IBot: NamePattern
IBotManager "1" *-- "0..n" IBot
IStartEnd <|.. IBot

class IDiscordBot
<<Interface>> IDiscordBot
IDiscordBot: DiscordClient
IBot <|.. IDiscordBot

class IMisskeyBot
<<Interface>> IMisskeyBot
IMisskeyBot: MisskeyClient
IBot <|.. IMisskeyBot

class ITwitterBot
<<Interface>> ITwitterBot
ITwitterBot: TwitterClient
IBot <|.. ITwitterBot

```

# ER図
準備中