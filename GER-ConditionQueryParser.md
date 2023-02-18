# Was ist der ConditionQueryParser
Das Interface ConditionQueryParser ist im Endeffekt ein Möglichkeit, Abfragen "Wenn, wenn sonst" in Text zu verfassen, mit Variabeln auszustatten und diese dann auswerten zu lassen um einen Ausgabe (das was zu tuen ist) zu erhalten. Alle QueryParser(AbfrageParser) sind in verschiedene Ebenen zu unterteilen:

## BaseConditionQuery
Die BaseConditionQuery Methode ist dafür da um einfachste boolische Werte zu determinieren.
```
public boolean parseBaseConditionQuery(String conditionQuery);
```

Der String conditionQuery ist hier als die eigentliche Abfrage in Textform zu sehen. Die muss aber in einem bestimmten Format geschrieben sein. Dabei gilt:
```
"Wert1:Vergleichoperation:Wert2"
```
Mögliche Vergleichsoperatoren sind:
```
Für Boolische(true/false) gelten:
"==" für "gleich"
"!=" für "ungleich"
Beispiel: "true:==:false" gibt false(falsch) heraus.

Für Numerische Werte(10 oder 10.1)(integer, long, float und double) gelten:
"==" für gleich
"!=" für ungleich
">"  für Wert1 ist größer als Wert2
"<"  für Wert1 ist kleiner als Wert2
">=" für Wert1 ist größer oder gleich als Wert2
"<=" für Wert1 ist kleiner oder gleich als Wert2

Für Textwerte(Einzelne Zeichen, Wörter oder ganze Sätze) gelten:
"eq"(equals)                      für gleich
"neq"(not equals)                 für ungleich
"eqic"(equalsIgnoreCase)          für gleich ungeachtet der Groß- und Kleinschreibung
"neqic"(not equalsIgnoreCase)     für ungleich ungeachtet der Groß- und Kleinschreibung
"cont"(contains)                  für enhält
"ncont"(not contains)             für enthält nicht
"contic"(containsIgnoreCase)      für enthält ungeachtet der Groß und Kleinschreibung
"ncontic"(not containsIgnoreCase) für enthält nicht ungeachtet der Groß- und Kleinschreibung
```

## SimpleConditionQuery
Die SimpleConditionQuery ist dafür da einfache Abfragen, welche aus mehreren Boolischen Anweisungen bestehen zu determinieren.
```
public Boolean parseSimpleConditionQuery(String conditionQuery, LinkedHashMap<String, Boolean> variables);
```

Anzumerken sein, bei der Anwendung dieser Methode kann diese "null" als Wert rausgeben, falls die Abfrage nicht korrekt geschrieben wurde. Bspw. Wenn klammern auf aber nicht zu gehen etc. Auch sei zu sagen, dass hier schon alle Variabeln als boolische Werte als HashMap angegeben werden müssen. Heißt, es gibt keine direkte Verbindung zwischen der Methode BaseConditionQuery und der SimpleConditionQuery.

## BranchedConditionQuery
Die Hauptmethode ist die BranchedConditionQuery. Sie besteht aus 2 Möglichkeiten:
```
public ArrayList<String> parseBranchedConditionQuery(UUID uuid, ArrayList<String> conditionQuery_Vars_Output_List,
			boolean asEvent, String pluginnameForPossibleEvent)

und 

public ArrayList<String> parseBranchedConditionQuery(UUID uuid, ArrayList<String> conditionQueryList,
			LinkedHashMap<String, String> variables, LinkedHashMap<String, ArrayList<String>> outputOptions,
			boolean asEvent, String pluginnameForPossibleEvent)
```
Methode 1 ist vorallem dafür da, alles, Abfrage/Variabeln/Ausgabe, aus einer List<String> herauszuholen(Einer möglichen Config oder ähnlichem). methode 1 sortiert alles für sich selbst und gilt dann alles weiter der Methode 2 weiter.
```
Eine Config basierende Abfrage könnte so aussehen(Muss NICHT in dieser Reihenfolge sein):
ConditionQuery:
- if:(a && b || c):abc_def.ddd
- elseif:(a && b && c) || d:abc_def.eee
- else:(d || e) && f):abc_def.fff
- output:cmd:/warp p
- output:spigotcmd:/warp p
- output:bungeecmd:/warp p
- output:event:pluginname:blub_bla
- a:true
- b:10:>:5
- c:Evan:eq:Todd
- d:var=sale-shop_creation_amount_:>:5
- e:var=sale-shop_creation:==:true
- f:var=PlayerName:eq:Avankziar
```
Nun wie wird vorgegangen? Zuerst wird alles nach Abfrage(if, elseif und else), Variable(a:.... etc.) und nach Ausgabe(output:...) sortiert. Danach werden die 

Methode 2 händelt dann die eigentliche Komplexe Abfrage. Anders zu der SimpleConditionQuery handhabt es seine Variabeln als HashMap mit Key und Value als String. Das bedeutet, dass hier auch externe Variabeln verarbeitet werden können. Mehr dazu weiter unten.
