# A1 Wortschatz Trainer

Ein Vokabelquiz für die Konsole zum Deutschlernen auf A1-Niveau, geschrieben in Java.

## Funktionen
- Zufällige deutsche Wörter (Begrüßungen, Verben, Nomen, Fragewörter)
- Du wählst selbst, wie viele Wörter abgefragt werden
- Wörter wiederholen sich innerhalb einer Runde nicht
- Mehrere richtige Übersetzungen werden akzeptiert (z. B. „Bitte“ = „please“ oder „you're welcome“)
- Groß- und Kleinschreibung spielt bei den Antworten keine Rolle, der Punktestand wird nach jedem Wort angezeigt

## Projektstruktur
| Datei | Zweck |
|-------|-------|
| `VocabularyTrainer.java` | Hauptprogramm, Quiz-Schleife und Eingabeprüfung |
| `Word.java` | Ein deutsches Wort mit seinen akzeptierten Übersetzungen |
| `WordList.java` | Der A1-Wortschatz |

## Ausführen
Benötigt Java 11 oder neuer.

```
javac *.java
java VocabularyTrainer
```

## Beispiel
Die Ausgaben des Programms sind auf Englisch:

```
Enter your name: Sam
How many words do you want to be quizzed on? (1-52): 3
What is "der Apfel" in English? apple
Correct! Your score is now 1.
```

## Ideen für die Zukunft
- Wörter aus einer CSV-Datei laden
- Unit-Tests mit JUnit hinzufügen
- Eine grafische Oberfläche (GUI) ergänzen

## Autor
Youssef Mtiri
