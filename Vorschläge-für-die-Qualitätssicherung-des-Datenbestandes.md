Um aus einem Datensatz so viel wie möglich raus holen zu können, muss der Datensatz von einer bestimmten Qualität sein, da sonst die weitere Arbeit für denjenigen erschwert wird, der danach den Datensatz benutzten möchte. Da uns bei diesem Datensatz einige Inkonsistenzen aufgefallen sind, schreiben wir nun ungefähre „Richtlinien“ auf, wie ein guter Datensatz aussehen könnte, anhand der bisherigen Spalten der jetzigen CSV-Datei. 

Sowohl bei den **Autoren** als auch bei den **Editoren** wäre es gut, wenn der Name ganz ausgeschrieben wird. Einige Namen waren der Vorname abgekürzt. Bei abgekürzten Namen kann man eventuell nicht den genauen Autoren bzw. Editoren ohne weitere Informationen herausfinden. 

Bei der Spalte für die **Typen** kommt es darauf an wo und wie man am Ende die Daten benutzen möchte. Anhand unseres Beispiels mit Wikidata sind einige Typen dort nicht vorhanden. Zum Beispiel „paperr“ und „papern“ gibt es separat in Wikidata nicht, diese Typen stellen wir mit dem Typen „article“ dar.  An sich ist es die Aufgabe des Entwicklers die Daten auf die Datenbank zu bringen und auf solches zu achten, aber wenn man eventuell von vorneherein gängigen Datentypen benutzt erleichtert man damit die Arbeit des Entwicklers. Als kleine Übersicht haben wir eine Tabelle mit den Datentypen aus dem Datensatz und den möglichen Datentypen auf Wikidata erstellt (https://github.com/code-openness/Data/issues/28).
 
Bei **Startpage** und **Endpage** sollte man sich entscheiden zwischen dem gängigen Zahlensystem oder dem römischen Zahlensystem. In einer Spalte nicht beide Systeme vermischt und außerdem keine Artikelnummern. Wenn Artikelnummern vorhanden sind, dann eine extra Spalte dafür anlegen, da Seitenzahlen nicht dasselbe sind wie Artikelnummern. 

In der Spalte **Year** gibt es Einträge, die nur das Jahr der Publikation beinhalten, aber manche Einträge bestehen aus dem vollständigen Datum, also TT.MM.JJJJ. Wenn die Spalte schon Year und nicht Date genannt wird, dann wäre es für die Einheitlichkeit besser wirklich nur das Jahr hinzuschreiben, oder überall das ganze Datum, so wie es einem zur Verfügung steht, aber in der ganzen Spalte Einheitlich. 

Für den Ort (Spalte **place**) wäre es am besten nicht nur das Land aufzulisten, sondern zur besseren Eingrenzung auch die Stadt. 

In der Spalte **X4** steht die **DOI**, bei der ist es wichtig das der vollständige DOI-Link vorhanden ist. Die fehlenden DOIs wurden von uns mithilfe von CrossRef Api ( oder Web of Science API) hinzugefügt.
 
Einige Spalten enthalten nur sehr wenig Daten, wie zum Beispiel **Comment** (ca. 88% leere Zellen), **Link** (ca. 88%), **Relation** (ca. 84%), **Conference** (ca. 95%), **Issue** (ca. 50%) und **vol** (ca. 50%). Diese weiter aufzufüllen ist per Hand für einen Entwickler sehr arbeits- und zeitaufwendig. Um die Daten gut zu visualisieren oder weiterzuverarbeiten sind es daher in einigen Spalten zu wenige. Es wäre besser, wenn solche Spalten angelegt werden, diese auch möglichst vollständig auszufüllen. 

Dies sind jetzt einige Vorschläge, wie man die Daten von vorneherein dokumentieren kann. Das wichtigste dabei ist eigentlich, dass die Daten in einer Spalte einheitlich formatiert sind, damit keine Inkonsistenzen entstehen. 
