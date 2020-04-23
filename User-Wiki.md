# An open-source advanced chat add-on for users and developers.
Modular, Fully customizable and developer friendly EasyChat provides a good amount of features for both users and developers.

EasyChat aims to be easy but also to provide a good amount of features at the same time, for that a lot of settings for customization have been added through the development.

#### Default Tabs
- The "Global" tab is basically the chat, type from here to chat with others players.
- The "PM" tab is where you can send private messages to others players.
- The "Admin" tab is where server admins can talk in a private channel.
- The "Macros" tab is for creating chat macros that can be invoked from the chat using `<mymacroname>my text`.
- The "Lua" tab is for developers, you can run lua code from there.

#### Typing Modes
As you probably noticed when you're typing in the main tab("Global") you have a small button next to the area of where you are typing to text other players. This button shows you current mode of typing and allows you to change it (you can also use tab with chat empty).

There are 4 default modes for EasyChat by default:
- "Say" mode, is the basic mode it allows you to talk with other players like with the default chat.
- "Team" mode, the basic team chat mode, functionality will differ depending on what the gamemode you're playing is.
- "Local" mode, allows you to talk to nearby players, you can change the distance at which player will be albe to see what you typed with easychat_local_msg_distance console command.
- "Console" mode, allows you type in your console from the chat.

#### Chat Tags
EasyChat comes in with "chat tags" these allow you to modify how your text looks like! 

For example if you wanted rainbow text you could use the following text: `<hsv=t()*300>Rainbow Text!`. Typically chat tags are formatted like this: `<tag_name=value1, value2, ...>`. Some tags like the `hsv` tag can take "math expressions" as input, for a full list of the mathematical functions that can be used you can check [this](https://github.com/Earu/EasyChat/blob/master/lua/easychat/client/expressions.lua#L1).

The list of all chat tags available in EasyChat can be found in settings -> chathud.

#### Console Commands
You can find out about all EasyChat console commands by typing `find easychat` in your console.


#### WARNING
This wiki is non-exhaustive, due to how developers can expand EasyChat not all features are going to be documented here