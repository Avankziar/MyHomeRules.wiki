# Plugin
```
state 24.03.2021
name: MyHomeRules
main: main.java.me.avankziar.myhomerules.spigot.MyHomeRules
version: 4
author: Avankziar
api version: 1.16
description: A rules accepting plugin
website: https://www.spigotmc.org/resources/my-home-rules.79165/
```

# Config
```
Language: GER
Mysql:
  Status: false
  Host: 127.0.0.1
  Port: 3306
  DatabaseName: mydatabase
  SSLEnabled: false
  AutoReconnect: true
  VerifyServerCertificate: false
  User: admin
  Password: not_0123456789
  TableNameI: MyHomeRulesPlayerData

# RunTaskTimer is in minutes, when the notification (that you have to accept the rules) should be repeated.
RunTaskTimer: 1

# KickEndTimer is in minutes how long the player has to accept the rules after the last notification.
KickEndTimer: 1

# How often the notification should come.
HowOftenSendMessageBeforeKick: 4

# The special command to accept the rules too. (This will be redirected internally to the default command.
CustomCommand: /dsgvo

# The boolean to set when and if the list of commands are executed on accept and revoke.
Use:
  CommandByAccept: true
  CommandByRevoke: false

# The actual command lists
# If it starts with player, it will be executed for the player, but AS this player.
# If it starts with console, it will be executed in the console.
# %player% is a replacer for the player name.
CommandsBy:
  Accept:
  - player<->default test %player%
  - console<->default test %player%
  Revoke:
  - player<->default test %player%
  - console<->default test %player%

# Do not touchy
Identifier:
  Click: click
  Hover: hover
Seperator:
  BetweenFunction: '~'
  WhithinFuction: '@'
  Space: +
  HoverNewLine: ~!~
```

# Languages
I will not explain the language files in the wiki, because there is actually nothing to explain.<br>
Except that about 450 languages are supported but only English and German are included by default. If you use other languages, so you can send me your translation, then I maintain them.
Here a pictorial indication, which languages are supported:
![ISO639-2B](https://user-images.githubusercontent.com/48923414/103370012-fab64d80-4acb-11eb-9b3f-3e7a133d0e4c.JPG)
*** Translated with www.DeepL.com/Translator (free version) ***

