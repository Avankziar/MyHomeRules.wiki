To talk about commands, you first need to know that this plugin uses a so-called CommandTree. This CommandTree is there to split all commands like a tree, from bottom to top. The root is the actual command, e.g. /money.

After that follows the first argument, which can contain further arguments, which again contain further/other arguments etc..
Because of the same structure, I used a Yaml file, the "commands.yml", which contains all commands, associated permissions, ingame suggestions and explanations (In English). <br>**All variables are completely changeable!** <br>Means in plain text, you can rename the commands, permission etc. all to change them according to your ideas.

What follows now is the "commands.yml" in the basic state with the extended explanations.


***

# Base
(The General Commands)<br>
This command is an information command. It gives in in-game chat all the commands usable by the player, with the explanations from the respective "language" file. The output in the chat is clickable, and then puts into the chat line what is in the "commands.yml" under "Suggestion".


| command | description |
| ------------- | ------------- |
|**/rules**|Info command, for all kinds of server information.|
|**/rules accept**|Accepts the rules. If already accepted, you can see when it was accepted.
|**/rules info**|Shows all commands of the plugin.|
|**/rules revoke**|Revokes the acceptance of the rules. After that you will be kicked.|
|||