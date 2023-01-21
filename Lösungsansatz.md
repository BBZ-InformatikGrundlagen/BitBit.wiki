Lösungsansatz
Die Grundidee ist folgendes:
Das Einhorn besitzt einen Microbit und ein Batteriepacket, welche zwei Motoren ansteuern.
Pro Rad ein Motor. Wenn beide Motoren angesteuert werden fährt es geradeaus. Für eine Kurve wird das Kurvenäussere Rad angetrieben.
Somit wäre die Grundanforderung vom Programmablauf einen festgelegten Pfad abfahren klar.
Zusätzlich soll eine Fernsteuerung zum Starten des festen Pfades mit einem weiteren Microbit ausgelöst werden. Über einen Knopf soll ausgewählt werden ob er einen festen Pfad abfahren soll oder über den Neigungssensor im Microbit der Fernsteuerung frei zu fahren.

Problem: Am meisten hat uns Docker Probleme gemacht somit konnten wir die Codes nicht compilen.
Lösung: Docker und Lancasterbibilothek alles Löschen und neu Installieren.

Problem: Microbit-Fernsteuerung mit Microbit-Einhorn verbinden.
Lösung:  Bibilotheke von Lancaster besitzt eine solche Funktion dies wurde auf unser Projekt angepasst

Problem: Fernsteuerung reagiert sehr träge oder bleibt hängen.
Lösung: Wir haben die Anzeige auf der Kontrolliert werden kann welche Richtung gesteuert wird mittels Scroll anstelle von Print benutzt.

Problem: Die Achsen der Inventorskit-Motoren sind zu klein für die üblichen Modelbauräder.
Lösung: Die Räder wurden mittels CAD und 3D-Drucker hergestellt.

Problem: Unterbringung der Komponenten.
Lösung: Aus Pappe und Kunsstoff das Gehäuse und gefaltet und geklebt.

Problem: Beim Freien Fahren wird nur der erste Befehl angenommen und bleibt dann hängen
Lösung: Der Knopf muss gedrückt gehalten werden während des Freien fahrens. ManageString in jedes If Else einfügen. 

Problem: Die Räder Drehen sich nicht weil die Motoren zu schwach sind
Lösung: Stärkere Motoren installieren(Aufgrund von Verzögerungen reicht die Zeit nicht mehr welche zu beschaffen)
