# Minesweeper für's Terminal: 
Ein kommandozeilenbasiertes Minesweeper-Spiel in C++.

![Eine ganze Partie vom ersten Feld bis zum Sieg](docs/partie.gif)

<img width="1026" height="376" alt="image" src="https://github.com/user-attachments/assets/7c481bfc-d974-4d6e-bac6-d2ec15415116" />

## Voraussetzungen
* Linux-Betriebssystem
* C++ Compiler (z. B. g++)
* CMake
* Make

## Installation und Start

```bash
git clone https://github.com/bogtube/Minesweeper-CLI.git
cd Minesweeper-CLI
mkdir build && cd build
cmake ..
make
./minesweeper
```

## Aufbau

Spiellogik und Anzeige sind getrennt:

* `Code/Logik/`: Spielfeld, Minen verteilen, Nachbarminen zählen, Aktion beim Aufdecken
* `Code/Optik/`: Ausgabe des Spielfelds im Terminal
* `Code/main.cpp`: Eingabe und Spielschleife

## Spielen

Nach dem Start des Programms werden Sie gebeten, die Parameter für das Spielfeld (Höhe, Breite) sowie den Schwierigkeitsgrad (in Prozent) einzugeben.
### Steuerung

<img width="1013" height="543" alt="image" src="https://github.com/user-attachments/assets/c7da63fa-397d-4331-a1df-5a3db72fb680" />

Die Eingabe der Züge erfolgt über die Tastatur nach folgendem Format:
[Aktion] [X-Koordinate (Spalte)] [Y-Koordinate (Zeile)]

### Spielziel
Das Spiel ist gewonnen, wenn alle Felder, die keine Minen enthalten, aufgedeckt wurden. Das Spiel ist verloren, sobald ein Feld mit einer Mine aufgedeckt wird.
   

