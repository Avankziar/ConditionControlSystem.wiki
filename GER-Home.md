# Beschreibung
ConditionControlSystem ist im Hintergrund arbeitendes Plugin, welches eine Aufgabe hat, die Verwaltung von ConditionEntry (Bedinungseintrag). Bedeutet, dass externe Plugins über InterfaceHub, ihre Condition registrieren lassen und dann können alle anderen Plugins diese abfragen um diese für bestimmte Zwecke zu nutzen. Condition können Wahrheitswerte (true/false), Numerische Werte und Text sein.<br>
CCS hat aber noch eine weitere Hintergrundmechanik, die ConditionQueryParser Funktion. Die CQP hat die Aufgabe, verschiedenste Abfrage als Test in eine boolische (true/false) Wert umzuwandeln und dann eine Aktion zu tätigen, falls der boolische Wert zutrifft. Somit kann in Textform "Wenn, sonst wenn" (if, else if, else) Abfragen getätigwerden. All dies mit Variablen. (Je nachdem welche Variabeln es sind, muss ein dritt-Plugin diese selbst einsetzten). Es gibt aber auch alle Standartvariabeln, welches CCS selbst einsetzt. Darunterfallen die eigenen ConditionEntrys, welche auch mit BMC Boni/Mali System verknüpft werden kann, sowie verschiedenste Vanilla Werte und PlacerholderApi Werte.

# Features
- Verwalten aller Condition
- Handhabung von Abfragen als Text