# Was ist eine Condition
Eine Condition(dt. Bedingung) ist einfach ein Eintrag. Dieser Eintrag wird als Text abgespeichert. Jedoch kann dieser Eintrag als Wahrheitswert(true/false), als Ganzzahl(10) und Gleitkommazahl(10.00) oder natürlich auch als Text(Ein oder mehrere Wörter und Zeichen). Pro Conditionname und SpielerUUID kann man nun mehrere Conditions abspeichern. Alle eingetragenen Condition werden auch berücksichtig, wenn man mit dem [[ConditionQueryParser|GER-ConditionQueryParser]] diese abfragen lässt. (Mehr dazu da)

# Wie registriert man einen Condition
Um eine Condition zu registrieren/erstellen geht nur über die das [Interface Condition](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/condition/Condition.java) in der IFH-Anbindung.
Dort gibt es die Methode:
```
public boolean register(String conditionName, String displayconditionName, String...conditionExplanation)

@param conditionName, ist der interne Name der Condition. 
  Am besten ist es den so aufzubauen 'pluginname.toLowerCase()-<Der eigentliche Condition Name>'

@param displayConditionName, ist der Text, welcher im Chat angezeigt wird. 
  Dieser kann auch aus einem kleinen Satz bestehen, wenn ein Wort nicht reicht.

@param String...conditionExplanation, sind mehrere Sätze und Zeilen zum erklären der Condition.
```
Diese Methode registriert von externen Plugins ihre Condition.

# Hinzufügen einer Condition
Um eine Condition einem Spieler hinzuzufügen gibt es zwei Wege. Einmal wieder über das[Interface Condition](https://github.com/Avankziar/InterfaceHub/blob/main/src/main/java/me/avankziar/ifh/general/condition/Condition.java) in der IFH-Anbindung oder über dem CCS Befehl.<br>

## Via Interface
Im Interface gibt es 2 Methoden um eine Condition einem Spieler hinzufügen.
```
public void addConditionEntry(UUID uuid, String conditionName, String value, String internReason, String displayReason,
			String server, String world, Long duration);

@param uuid, ist die UUID des Spielers.

@param conditionName, ist der Bonus/Malus interne Name.

@param value, ist der Wert welchem den Spieler additiv oder multiplikativ hinzugefügt werden soll. (Je nach genutzer Methode).

@param internReason, ist ein Wort oder Satz, welcher intern genutzt wird um zu determinieren, warum der Spieler diesen Wert bekommen hat.
  Dieser sollte sehr einzigartig sein und sich durch gewisse Wiederholungen einfach zu unterscheiden um was es sich handelt.
  Bspw.: quest:kill_npc_y oder anderes.

@param displayReason, ist ein Wort oder Satz, welcher zu besseren Anzeige im Chat etc. genutzt wird.
  Bspw: Du hast den fiesen Schuft Y ausgeschaltet.

@param server, ist eine Variable, die man setzten kann, wenn man möchte, dass dieser Wert nur auf einem bestimmen Server aktiv ist.
  Diese Variable muss aber auch gesetzt werden, wenn man die Variable "world" angibt.

@param world, ist eine Variable, die man setzten kann, wenn man möchte, dass dieser Wert nur auf einer speziellen Welt aktiv ist.

@param duration, ist eine Zahl, welche definiert wie lange der Wert aktiv sein soll. Ist diese Variable null oder der Wert dahinter kleiner als 1,
  dann wird dieser Wert als permanenter Wert definiert.
```

## Via Command
Um einen Condition über einen Befehl zu erhalten gibt es den mitgelieferten Befehl von CCS. Dieser ist konsolenfähig, somit auch von anderen Plugins ausführbar.
```
/ccs add <Condition> <Spieler> <global/server:servername/world:servername:weltname> <Wert> <0/dd-HH:mm> <interner Grund> <Grund...>

<Condition> beschreibt den internen Namen, unter den die eigentliche Condition dann vermerkt sind.

<Spieler> ist der Spieler, welcher der Condition bekommt. Der Spieler muss nicht online sein. 
  Er muss aber auf dem Spieler schon mal gespielt haben.

<global/server:servername/world:servername:weltname> beschreibt unter welchem "Ort" der Condition gespeichert ist. 
  Anzumerken sei, dass alle immer alle globalen Wert gelten. Server gelten nur, wenn man auf dem Server sich befindet. 
  Und bei der world gilt nur, wenn man sich auf dem Server und der jeweiligen Welt befindet. 
  Alle Werte werden natürlich zusammen gerechnet die gepasst haben. Heißt bei dem Befehl muss entweder <global>, 
  <server:servername> oder <world:servername:weltname> stehen. 
  Dabei die servernamen und weltennamen natürlich sollten durch die eigentlichen Namen ersetzt werden.

<Wert> ist der eigentliche Wert. "true/false" gelten als Boolische Werte, "10 oder 10.0" als Zahlen.
  Der Rest wird als Text betrachtet.

<0/dd-HH:mm> definiert, mit Wert 0 ob es ein permanenter Condition ist oder mit dem Format wielange der Wert noch hält. 
  Als Beispiel 365-00:00 ist genau 1 Jahr.

<intern Grund> definiert in einem Wort, warum der Spieler den Condition erhalten hat. 
  Bedenkt, dass dieser Grund für alles Interne gedacht ist. Bspw. wenn man diesen Condition wieder löschen möchte.

<Grund...> definiert, warum der Spieler diesen Condition erhalten hat. 
  Dieser Text aus mehreren Wörter ist der später dargestellte Grund. Kann auch Farben enthalten.
```