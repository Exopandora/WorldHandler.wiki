The JavaScript interpreter comes with an instance of `UsercontentAPI` available for reference with `api`

Example: `api.addChatMessage("Hello World")`

Function                                                         | Description
---------------------------------------------------------------- | -------------------------------------------------------------------
String getValue(String id)                                       | returns the value stored by a button or element with id `id`
String getCommandArgument(int command, int index)                | returns the argument at index `index` of command `command`
void setCommandArgument(int command, int index, String object)   | sets the argument at index `index` of command `command` to `object`
void addChatMessage(Object object)                               | prints the object to the ingame chat

# ActionHelper #

Example:
```
var ActionHelper = Java.type('exopandora.worldhandler.helper.ActionHelper');
ActionHelper.displayGui();
```

Function                  | Description
------------------------- | ----------------------------------------------------------------------------
void backToGame()         | Closes the GUI
void back(String id)      | Tries to open the back content of content with id `id`
void open(String id)      | Tries to open the content with id `id`
void timeDawn()           | Sets the time to dawn
void timeNoon()           | Sets the time to noon
void timeSunset()         | Sets the time to sunset
void timeMidnight()       | Sets the time to midnight
void weatherClear()       | Sets the weather to clear
void weatherRain()        | Sets the weather to rain
void weatherThunder()     | Sets the weather to thunder
void difficultyPeaceful() | Sets the difficulty to peaceful
void difficultyEasy()     | Sets the difficulty to easy
void difficultyNormal()   | Sets the difficulty to normal
void difficultyHard()     | Sets the difficulty to hard
void gamemodeSurvival()   | Sets the gamemode to survival
void gamemodeCreative()   | Sets the gamemode to creative
void gamemodeAdventure()  | Sets the gamemode to adventure
void gamemodeSpectator()  | Sets the gamemode to spectator
void displayGui()         | Tries to open the World Handler GUI (same as pressing the activation button)
