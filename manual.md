# Bedienungsanleitung: Duel Fighter

## Programm starten

Voraussetzung: Java (JDK 17 oder neuer)

Im Ordner des Projekts in der Konsole eingeben:

```bash
javac DuelFighter.java
java DuelFighter
```

## Ablauf

1. Das Spiel zeigt den Startbildschirm mit den Regeln.
2. Gib deinen Namen ein und drücke Enter.
3. Zu Beginn jeder Runde siehst du die Rundennummer und die Lebenspunkte (LP) beider Kämpfer.
4. Wähle deine Aktion mit einer Zahl und drücke Enter:
   - `1` = Schlag
   - `2` = Tritt
   - `3` = Block
5. Der Computer wählt gleichzeitig eine zufällige Aktion.
6. Das Spiel zeigt beide Aktionen und den Schaden der Runde.
7. Der Kampf läuft weiter, bis ein Kämpfer 0 LP hat.
8. Am Ende siehst du den Sieger, die verbleibenden LP und die Anzahl der Runden.

## Aktionen

| Eingabe | Aktion | Wirkung |
|---|---|---|
| 1 | Schlag | 8 bis 12 Schaden, trifft immer |
| 2 | Tritt | 12 bis 20 Schaden, trifft nur mit 60 % Wahrscheinlichkeit |
| 3 | Block | Halbiert den Schaden des Gegners in dieser Runde, macht selbst keinen Schaden |

## Falsche Eingaben

Gibst du etwas anderes als 1, 2 oder 3 ein (z. B. 5 oder einen Buchstaben), erscheint eine Fehlermeldung. Danach kannst du die Aktion erneut eingeben.

## Tipps

- Der Tritt macht mehr Schaden, kann aber verfehlen.
- Der Block lohnt sich, wenn du wenig LP hast. Er schützt dich, bringt dich aber nicht näher zum Sieg.
