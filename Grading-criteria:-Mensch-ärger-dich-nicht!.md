<!-- https://github.com/skills/communicate-using-markdown -->


# Grading Criteria Programmieren T3INF1004
Bei diesen Grading Criteria handelt es sich um unsere Bewertung eine anderen Projekts. Wir haben am 13.02.2024 bewertet.
Das Github zum Projekt findet man unter den link: 
https://github.com/Amalia-Dann/Mensch_aergere_dich_nicht/tree/main/src


## FACHKOMPETENZ (40 Punkte)

# Die Studierenden kennen die Grundelemente der prozeduralen Programmierung. (10)
Durch die Verwendung von Klassen neben der Hauptdatei haben die Studierenden Methoden implementiert, die in den Objekten der Hauptdatei aufgerufen werden. Dies ermöglicht eine effizientere Nutzung von Code und Speicherplatz, da Funktionen nicht mehrmals im Code implementiert werden müssen. Die Klassen bieten eine Strukturierung des Codes und erleichtern die Wartung, wie beispielsweise die gamefield-Klasse, die die zentrale Verwaltung der Koordinaten ermöglicht.
Die klare Struktur des Codes wird durch die Nutzung von Funktionen sichergestellt, was die Lesbarkeit und Wartbarkeit des Codes verbessert.

# Sie können die Syntax und Semantik von Python (10)
Eine Stelle im Code, die die Kenntnis der Syntax und Semantik von Python demonstriert, ist die Methode zur Behandlung von Klickereignissen auf Buttons. Diese Methode wird jedes Mal aufgerufen, wenn ein Button angeklickt wird, und überprüft verschiedene Parameter wie die gewürfelte Zahl, die aktuelle Position und die Farbe der Figur. Die Verwendung von bedingten Anweisungen und Schleifen zeigt das Verständnis der Python-Syntax und Semantik.

# Sie können ein größeres Programm selbständig entwerfen, programmieren und auf Funktionsfähigkeit testen (Das Projekt im Team) (10)
Die Gruppe nutzte das Tool "Code With Me" von PyCharm für die gemeinsame Arbeit am Code und pushte regelmäßig Änderungen auf GitHub. Dies ermöglichte eine effektive Zusammenarbeit und Kontrolle über den Code während des gesamten Entwicklungsprozesses.


# Sie kennen verschiedene Datenstrukturen und können diese exemplarisch anwenden. (10)
Ein Beispiel für die Anwendung verschiedener Datenstrukturen im Projekt ist die Verwendung von Dictionaries. In einer Funktion, die die aktuellen Positionen der Figuren und die neuen Positionen der Figuren als Parameter erhält, wird ein Dictionary verwendet, um zu überprüfen, ob sich bereits eine andere Figur auf dem Zielfeld befindet. Die Verwendung von Dictionaries erleichtert den Datenabgleich und verbessert die Effizienz der Codeausführung.
Ein weiteres Beispiel für die Anwendung verschiedener Datenstrukturen im Projekt ist die Verwendung von Listen. In der GameField-Klasse werden Listen verwendet, um die Felder, Häuser und Zielfelder des Spiels zu speichern. Diese Listen ermöglichen eine effiziente Organisation und Verwaltung der Spielfelder und tragen zur übersichtlichen Struktur des Codes bei.

<img width="352" alt="1" src="https://github.com/salmuuki/miniature-potato/assets/152898241/b990b787-f315-415f-b7bb-953a4b9163a0">

Verbesserungsvorschläge zur Fachkompetenz:
Kommentare und Dokumentation: Ergänzende Kommentare im Code, um komplexe Abschnitte oder Entscheidungen zu erklären und die Lesbarkeit zu verbessern. Eine ausführliche Dokumentation der Klassen, Methoden und Funktionen erleichtert anderen Entwicklern das Verständnis des Codes.
Fehlerbehandlung: Implementiere Fehlerbehandlungsroutinen, um unerwartete Zustände oder Benutzereingaben zu behandeln und die Robustheit des Codes zu erhöhen.
Optimierung von Datenstrukturen und Algorithmen: die Verwendung von Datenstrukturen evaluieren und Algorithmen im Code und prüfen Sie, ob sie effizient sind. Gegebenenfalls könnten Optimierungen vorgenommen werden, um die Leistung zu verbessern.
Einheitlicher Programmierstil: sicherstellen, dass der Programmierstil konsistent ist und den gängigen Konventionen folgt, um die Lesbarkeit und Wartbarkeit des Codes zu verbessern.
Ein Beispiel, wo der Programmierstil inkonsistent ist, könnte sein, wenn verschiedene Teile des Codes unterschiedliche Namenskonventionen verwenden. Zum Beispiel:

<img width="361" alt="2" src="https://github.com/salmuuki/miniature-potato/assets/152898241/97f0027e-8783-4c04-9135-2332384364b4">

Im vorliegenden Code könnte eine Verbesserung darin bestehen, die Variable rand in der Methode roll_dice() in dice_number oder etwas Ähnliches umzubenennen, um eine konsistentere Namenskonvention im gesamten Code zu erreichen. Wenn alle Variablennamen dem gleichen Stil folgen, sei es CamelCase oder Snake Case, wird der Code leichter zu lesen und zu verstehen sein, was die Lesbarkeit und Wartbarkeit des Codes verbessert.

## METHODENKOMPETENZ (10 Punkte)

# Die Studierenden können eine Entwicklungsumgebung verwenden um Programme zu erstellen (10)

Verwendete Bibliotheken:

- Pygame
- sys
- importierte Klassen

<!-- zB -->
<!-- GIT -->
<!-- VSC -->
<!-- Copilot -->
<!-- other -->

<img width="246" alt="3" src="https://github.com/salmuuki/miniature-potato/assets/152898241/d73fb14b-5fdf-44eb-a25c-c7b39cf36b80">

Bibliotheken die in den Klassen verwendet wurden:

Nur in der Klasse Dice wird random verwendet

<img width="360" alt="4" src="https://github.com/salmuuki/miniature-potato/assets/152898241/c9dbf3a7-e0a1-4dc6-9942-e4f70bcbaff3">


## PERSONALE UND SOZIALE KOMPETENZ (20 Punkte)

# Die Studierenden können ihre Software erläutern und begründen. (5)
<!-- Jeder in der Gruppe: You have helped someone else and taught something to a fellow student (get a support message from one person) -->

# Sie können existierenden Code analysieren und beurteilen. (5)
<!-- Pro Gruppe:You have critiqued another group project. Link to your critique here (another wiki page on your git) and link the project in the critique, use these evaluation criteria to critique the other project. Make sure they get a top grade after making the suggested changes -->

# Sie können sich selbstständig in Entwicklungsumgebungen und Technologien einarbeiten und diese zur Programmierung und Fehlerbehebung einsetzen. (10)
<!-- Which technology did you learn outside of the teacher given input -->
<!-- Did you or your group get help from someone in the classroom (get a support message here from the person who helped you) -->



## ÜBERGREIFENDE HANDLUNGSKOMPETENZ (30 Punkte)

# Die Studierenden können eigenständig Problemstellungen der Praxis analysieren und zu deren Lösung Programme entwerfen (30)

Der Code zeigt eine erfolgreiche Implementierung einer grafischen Benutzeroberfläche mithilfe der Pygame-Bibliothek. Die Struktur des Codes ist gut durchdacht, mit klar definierten Klassen für Spielobjekte wie Spielbrett, Würfel, Figuren und Spieler. Dies deutet darauf hin, dass die Entwickler in der Lage sind, komplexe Problemstellungen zu analysieren und entsprechende Programme zu entwerfen.


## Kenntnisse in prozeduraler Programmierung:

# - Algorithmenbeschreibung
Die Implementierung von Algorithmen zur Steuerung der Spiellogik, insbesondere das Bewegen der Figuren basierend auf dem Würfelergebnis, zeigt ein tiefes Verständnis für algorithmische Problemlösungen.
# - Datentypen
Der Code verwendet effektiv verschiedene Datentypen für Spieler, Spielobjekte und Textinformationen. Dies zeigt ein Verständnis für die korrekte Verwendung von Datentypen in verschiedenen Kontexten.
# - E/A-Operationen und Dateiverarbeitung
Die Integration von Dateien für Bildressourcen, wie das Laden von Spielfeld- und Würfelbildern, zeigt Kenntnisse in E/A-Operationen und Dateiverarbeitung. Dies trägt zur visuellen Gestaltung des Spiels bei.
# - Operatoren
Operatoren werden angemessen eingesetzt, sowohl für mathematische Berechnungen als auch für bedingte Anweisungen. Dies deutet auf eine solide Beherrschung von Python-Operatoren hin.
# - Kontrollstrukturen
Die Verwendung von Schleifen und bedingten Anweisungen für die Ereignisverarbeitung und die Spiellogik ist korrekt und gut strukturiert. Dies zeigt die Fähigkeit zur effektiven Steuerung des Programmflusses.
# - Funktionen
Funktionen werden zur Modularisierung von Aufgaben verwendet, z.B. für das Zeichnen von Text oder das Rollen des Würfels. Dies trägt zur Lesbarkeit und Wartbarkeit des Codes bei.
# - Stringverarbeitung
Der Code nutzt Strings effektiv für Spielerinformationen und Anzeigetexte, was auf ein gutes Verständnis der Stringverarbeitung in Python hinweist.
# - Strukturierte Datentypen
Die Verwendung von Klassen für die Erstellung strukturierter Datentypen (Spielobjekte) zeigt einen ansprechenden Ansatz für die Organisation des Codes. Dies erleichtert die Wartung und Erweiterung des Programms.

# Allgemeines
Insgesamt zeigt der Code eine solide prozedurale Programmierung und ein tiefes Verständnis der relevanten Konzepte. Die klare Struktur, die Verwendung von Klassen, die angemessene Nutzung von Datentypen und die erfolgreiche Umsetzung von Algorithmen deuten auf fortgeschrittene Programmierfähigkeiten hin. Als Verbesserung könnte die Hinzufügung von Kommentaren und Dokumentation dazu beitragen, den Code noch verständlicher zu machen. 
