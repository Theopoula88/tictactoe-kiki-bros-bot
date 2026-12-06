# ⭕ Tic-Tac-Toe mit Kiki, Mick, Joti und Biskoti

Ein Tic-Tac-Toe-Spiel aus dem **kiki.bros.bot**-Projekt. Statt X und O spielst du mit den Köpfen der Figuren.

👉 **Jetzt spielen:** https://theopoula88.github.io/tictactoe-kiki-bros-bot/

## Die Figuren

| Figur | Wer ist das? |
|---|---|
| **Kiki** | mit den grün-blauen Haaren |
| **Mick** | im blauen Pulli, mit Brille und Hörgerät |
| **Joti** | der große Bruder mit der schwarzen Brille |
| **Biskoti** | der kleine Roboter mit Kopfhörern und Lorbeerkranz |

## Spielregeln

- Jeder Spieler wählt oben seine Figur – zwei Spieler können nicht dieselbe nehmen.
- Abwechselnd setzt ihr eure Figur auf ein freies Feld.
- Wer zuerst **drei in einer Reihe** hat (waagrecht, senkrecht oder diagonal), gewinnt – die Gewinner-Köpfe hüpfen.
- Spielmodus **„Zu zweit“** oder **„Gegen den Computer“**.
- Der Punktestand zählt Siege und Unentschieden. Wer beginnt, wechselt jede Runde.

## Mit eigenem Profilbild spielen

Spieler 1 kann statt einer Figur auch **sein eigenes Bild** nehmen und damit gegen Kiki, Mick, Joti oder Biskoti spielen.

1. Bei Spieler 1 auf den fünften Knopf **„+ Ich“** tippen und ein Foto auswählen. Am Handy geht auch direkt ein Selfie.
2. Optional den eigenen Namen eintragen.
3. Das Bild wird automatisch quadratisch zugeschnitten und rund angezeigt.

**Datenschutz:** Das Bild wird nirgendwo hochgeladen. Es bleibt nur im Browser auf dem eigenen Gerät gespeichert (`localStorage`). Mit „Bild entfernen“ ist es wieder weg.

## So denkt der Computer

1. Kann er selbst gewinnen? Dann macht er den Siegzug.
2. Kann der Gegner gewinnen? Dann blockiert er.
3. Ist die Mitte frei? Dann nimmt er die Mitte.
4. Sonst nimmt er eine freie Ecke oder irgendein freies Feld.

## Technik

- Eine einzige Datei: `index.html` mit HTML, CSS und JavaScript – ohne Frameworks oder Bibliotheken
- Der Code ist in nummerierte Abschnitte mit deutschen Kommentaren gegliedert
- Veröffentlicht mit GitHub Pages

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Das komplette Spiel |
| `kiki.png`, `mick.png`, `joti.png`, `boskoti.png` | Die runden Köpfe als Spielfiguren (das Biskoti-Bild heißt intern `boskoti.png`) |

---

Entstanden im Rahmen der Weiterbildung zur KI-Managerin (DSP Academy, Baustein 3: KI-gestützte Webentwicklung) – mit Unterstützung von Claude.
