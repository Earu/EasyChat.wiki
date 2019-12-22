EasyChat provides a plug and play module system, which makes it very easy to develop with.

#### Adding a module
As glua developer you probably already have made those silly little scripts using PlayerSay or OnPlayerChat hooks, well if you were looking for a place to put those little scripts, you can just put them in easychat/modules/ directory, its as simple as that.
In theory EasyChat can run everything as a module, if it placed correctly within its module directory.
 
 - A clientside script goes into modules/client/
 - A serverside script goes into modules/server
 - A shared script just goes in modules/
 
 
#### Adding a typing mode
To add a mode to EasyChat main tab its very easy, theres a function for it and its called ``EasyChat.AddMode``, this function has two parameters.

The first one is a string that will be the name of the mode, and the second one is a function. The function passed as second argument have one parameter which is a string, it is the currently typed DTextEntry text.

Example:
```lua
EasyChat.AddMode("Console",function(text) LocalPlayer():ConCommand(text) end)
```

#### Adding a tab
To add a tab to EasyChat, you need to use ``EasyChat.AddTab`` which has two parameters.

The first parameter is a string that is the name of the tab, and the second one is a vgui panel.
/!\ you must create the panel with vgui.Create before adding it as a tab/!\

Example:
```lua
local panel = vgui.Create("DPanel")
EasyChat.AddTab("A new tab",panel)
```

#### Auto-focus
EasyChat has an auto-focus feature that allows you to set a panel the user will be focused on when your tab will be active.
For that to happen you need to use ``EasyChat.SetFocusForOn``, the function has two parameters.

First parameter is a string, its the name of your tab, and the second one is the panel that the user will be focused on when opening your tab and pressing keys.

Example:
```lua
local tabname = "test"
local panel = vgui.Create("DPanel")

EasyChat.AddTab(tabname,panel)
local textentry = panel:Add("DTextEntry")
EasyChat.SetFocusFor(tabname,textentry)
```
#### Notifications
Like for the private message tab you can create notifications for your tab by using the function ``EasyChat.FlashTab``, this function has one argument.

The only argument of that function is the name of your tab, afterward it will proceed to flash it as the function name says.
Each time FlashTab is called, it creates a new notification, the user will be shown those notifications when chatbox is opened.

Example:
```lua
local tabname = "test"
local panel = vgui.Create("DPanel")

EasyChat.AddTab(tabname,panel)
EasyChat.FlashTab(tabname)
EasyChat.FlashTab(tabname)
```
Output:
"EC ⮞ 2 new notifications from test"

### Shortcuts
EasyChat provides a way to "emulate" keyboard shortcut, there are two functions with the same paramaters that allows such thing,``EasyChat.AddALTShortcut`` and ``EasyChat.AddCTRLShortcut``. The first parameter is the second key combination, the second the function that will be called when the key is pressed, the function has 5 paramaters, the textentry panel, its text, the caret pos, the text before caret, and the text after caret, if you want to change the current text typed you need to return a string.

Example:
```lua
EasyChat.AddCTRLShortcut(KEY_BACKSLASH,function(panel,text,caretpos,pretext,posttext) return "" end)
```
The example above will remove everything from the textentry if you press CTRL+BLACKSLASH, for a panel to use the registered shortcuts you need to use ``EasyChat.UseRegisteredShortcuts``. This function has 3 parameters, the panel you want to use it on (should be a textentry or a child of such), the last key that was pressed and the current key that is getting pressed ie ``EasyChat.UseRegisteredShortcuts(panel,lastkey,currentkey)`` 

### Settings

You can register convars of your modules via ``EasyChat.RegisterConvar``, it will create a specific tickbox in the settings tab for the passed convar, you must also provide a description to go along the tickbox. This will work only in a module context, which means you can't add settings after easychat has initialized.

Example:
```lua
local cvar = CreateConVar("hello_world","1",FCVAR_ARCHIVE,"Hello world!")
EasyChat.RegisterConvar(cvar,"Say hello world!")
```

### ChatHUD Tags

With the latest version of EasyChat you have been granted the ability to create fun and useful things with the chathud. Easychat's chathud has "tags" those tags can be created very easily like so:

```lua
local chathud = EasyChat.ChatHUD

local my_part = {
    Usable = true, -- Defines if players can use your part in the chat.
    OkInNicks = true, -- Defines if its okay to display this part when used in player nicknames.
}

-- str: The parameters passed by the player using the tag as a single string.
function my_part:Ctor(str)
    -- Initialise your part properties in there

    return self -- Never forget to return self in your constructor!
end

function my_part:ComputeSize()
    -- This is where you set the Size property.
    -- If you're not rendering anything with this part 
    -- you should probably not override this function.
    self.Size = { W = 0, H = 0 }
end

-- ctx: Drawing context, can be used to pass variables around, push matrices etc...
function my_part:Draw(ctx)
    -- This is where you should draw cool things, text, rectangles and whatnot.
    -- This is run within a HUDPaint hook (2d context).
end

function my_part:LineBreak()
    -- This is a very important function if you're rendering anything that has a size.
    -- It defines what behaviour the chathud should follow when your part is too big for 
    -- the current line.
end

-- line: The line at which your part is about to get pushed to.
-- last_index: The position of the last part of the line where your part is about to get pushed.
function my_part:PreLinePush(line, last_index)
    -- Anything you want to do before your part is pushed onto a line of the chathud.
end

function my_part:PostLinePush()
    -- Anything you want to do after your part is pushed onto a line of the chathud.
end

-- Let's register our part, so players can use it.
-- It would be as following: <coolpart=param1,param2>text
chathud:RegisterPart("coolpart", my_part)
```

More examples on how to create new tags (parts) can be found [here](https://github.com/Earu/EasyChat/blob/master/lua/easychat/client/default_tags.lua).

### HOOKS

If you need to run some things at specific time relatively to easychat, then this section is for you.
Here's the list of hooks easychat runs.

Shared:
```
ECInitialized - ran when everything has initialized, no argument passed
ECDestroyed - ran when easychat gets destroyed (when disabled or reloaded), no argument is passed
ECOpened - ran when a player opens easychat (always return localplayer on client), the player opening the chat is passed
ECClosed - ran when a player closes easychat (always return localplayer on client), the player closing the chat is passed
ECPreLoadModules - ran before easychat loads modules 
ECPostLoadModules - ran after easychat loaded modules
```

Client:
```
ECOpenURL - ran when a player attempts to open an url, the url is passed, return false to prevent opening of the url passed
ECShouldOpen - ran before the chatbox opens, return false to prevent the chatbox from opening
```