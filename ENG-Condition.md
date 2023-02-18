# What is a Condition
A condition is simply an entry. This entry is stored as text. However, this entry can be stored as truth value(true/false), as integer(10) and floating point number(10.00) or of course as text(One or more words and characters). For each condition name and playerUUID you can now store several conditions. All entered conditions will be taken into account, if you query them with the [[ConditionQueryParser|ENG-ConditionQueryParser]]. (More there)

# How to register a condition
To register/create a Condition only goes through the [Interface Condition](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/condition/Condition.java) in the IFH connection.
There is the method:
```
public boolean register(String conditionName, String displayconditionName, String...conditionExplanation)

@param conditionName, is the internal name of the condition. 
  It is best to build it like this 'pluginname.toLowerCase()-<The actual condition name>'

@param displayConditionName, is the text which will be displayed in the chat. 
  This can also consist of a small sentence if one word is not enough.

@param String...conditionExplanation, sind mehrere Sätze und Zeilen zum erklären der Condition.
```
Diese Methode registriert von externen Plugins ihre Condition.

# Adding a condition
To add a condition to a player there are two ways. Once again via the [Interface Condition](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/condition/Condition.java) in the IFH connection or via the CCS command.

## Via Interface
In the interface there are 2 methods to add a condition to a player.
```
public void addConditionEntry(UUID uuid, String conditionName, String value, String internReason, String displayReason,
			String server, String world, Long duration);

@param uuid, is the UUID of the player.

@param conditionName, is the condition internal name.

@param value, is the value to be added to the player additively or multiplicatively. (Depending on the method used).

@param internReason, is a word or phrase which is used internally to determine why the player got this value.
  This should be very unique and easy to distinguish by certain repetitions what it is about.
  For example: quest:kill_npc_y or other.

@param displayReason, is a word or phrase which is used for better display in chat etc.
  E.g: You have killed the nasty villain Y.

@param server, is a variable you can set if you want this value to be active only on a specific server.
  But this variable must also be set if you specify the variable "world".

@param world, is a variable you can set if you want this value to be active only on a specific world.

@param duration, is a number that defines how long the value should be active. If this variable is zero or the value behind it is less than 1,
  then this value is defined as permanent value.
```

## Via Command
To get a condition via a command there is the supplied command of CCS. This command is console-compatible, so it can also be executed by other plugins.
```
/ccs add <Condition> <player> <global/server:servername/world:servername:worldname> <value> <0/dd-HH:mm> <internal reason> <reason...>

<Condition> describes the internal name under which the actual condition are then noted.

<Player> is the player who gets the condition. The player does not have to be online. 
  But he must have played on the player before.

<global/server:servername/world:servername:worldname> describes under which "location" the Condition is stored. 
  It should be noted that all always apply all global value. Server only applies if you are on the server. 
  And for the world applies only if one is on the server and the respective world. 
  All values are of course calculated together that fit. Means with the command must either <global>, 
  <server:servername> or <world:servername:worldname>. 
  Thereby the servernames and worldnames of course should be replaced by the actual names.

<value> is the actual value. "true/false" are considered boolean values, "10 or 10.0" are considered numbers.
  The rest is considered as text.

<0/dd-HH:mm> defines, with value 0 if it is a permanent condition or with format how long the value will last. 
  As an example 365-00:00 is exactly 1 year.

<internal reason> defines in one word why the player received the Condition. 
  Keep in mind that this reason is for everything internal. For example, if you want to delete this condition again.

<Grund...> defines why the player received this condition. 
  This text of several words is the reason presented later. May also contain colors.
```