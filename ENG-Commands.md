# Foreword
All commands and associated permissions are changeable! Everything what follows are the standard settings!<br>
<b>Tip: If for a permission group only one permission is to be assigned in each case, in order to make everything somewhat simpler, one can set this in commands.yml with all commands. So sparrt man sich Arbeit. Simply move the yml to the other servers.</b>

# Character meaning
Commands always use characters to describe states. Therefore here follows a list for understanding.
* [] = argument is optional
* <> = argument must be used
* [<> <> []] = argument series is optional, but if used, argument 1 and 2 are mandatory, argument 3 is still optional
* <[] &lt;&gt;> [] [] = Argumentenreige ist Plicht, jedoch bei einer Angabe von 2 Argumenten, ist das 1 Argument nicht mehr optional.
* Page numbers always start at 0.

# Befehle
|Use|Description|
|---------|---------|
|/ccs|InfoCommand for all commands of the CCS plugin, which you have the permission for.|
|/ccs add &lt;Condition&gt; &lt;Player&gt; &lt;global/server:servername/world:servername:weltname&gt; &lt;Value&gt; &lt;0/dd-HH:mm&gt; &lt;Internal reason&gt; &lt;Reason...&gt;|Adds a condition to the given player.|
|/ccs entry [page] [player name] [global/server/world]|Lists all active conditions of the player with hover explanation.|
|/ccs registered [page]|Lists all plugin based registered condition.|
|/ccs remove &lt;Condition&gt;&lt;Player&gt; &lt;Internal reason&gt;|Removes a Condition from the specified player.|