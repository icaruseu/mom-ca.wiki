1) Neben der alternativen Datierungsform Jahr/Tag/Monat, Einzeldatierung, Zeitraum von_bis etc. (siehe Erfassungsmaske) ist es wichtig, dass auch das Feld „Datierung_Text“ ausgefüllt werden muss. Dieses dient den Kollegen in Köln, das Datum der Urkunde mit dem Ausstellungsort im Regest zu generieren. Das erspart uns und v.a. den Kollegen in Köln viel Arbeit.

2) Bei den Feldern „Orts-, Personen- und Sachindex“ müssen die vorgeschriebenen $$ Trennungen unbedingt vorgenommen werden. Ohne diese ist ein Upload nicht/nur schwer bzw. mit erheblichem Mehraufwand verbunden.

# Weitere Hinweise
## Datum

7 Stellen auf 8, weil vor einstelligen Tagesangaben die 0 fehlt:

betroffene Zellen markieren

Zellen formatieren

benutzerdefiniert: x#

Zellen markieren und mit strg-c in Editor

x ersetzen durch 0

Wieder kopieren und in erste betroffene Zelle in Excel einfügen

Zellen formatieren

Benutzerdefiniert: auf Standard zurücksetzen

fertig
## Spalten zusammenführen

Erfolgt mit dem Befehl "Verketten"

1. die betroffenen Spalten in ein eigenes Tabellenblatt kopieren

2. in das erste Feld der rechts davon benachbarten Spalte den Befehl einfügen, welche beiden Felder verkettet werden sollen, z. B: =VERKETTEN(A2;B2) &#x26;#x26;#x26;#x3e;&#x26;#x26;#x26;#x3e; jetzt werden die Inhalte der Felder a2 und b2 in c2 zusammengeführt.

3. STRG-C mit dem zusammengfeührten Feld (c2)

4. gesamte c-Spalte markieren bis Ende der Datensätze

5. STRG-V und alle Felder werden verkettet

6. Verkettete Spalte in Editor kopieren, damit die Excel-Formatierung entfernt wird

7. Aus Editor in Excel zurück kopieren und FERTIG

## Automatische Nummerierung von Spalten

in erste Zeile "1"

in zweite Zeile "2"

beide Felder markieren

schwarzes Rechteckchen an der linken unteren Ecke des unteren Feldes nach unten ziehen, so weit man die Nummerierung haben will 