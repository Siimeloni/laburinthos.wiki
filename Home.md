Willkommen im ***laburinthos*** Wiki!

laburinthos **wird** ein Labyrinth-Generator mit drei verschiedenen Algorithmen.
- [*Binary Tree* Algorithmus](https://github.com/Siimeloni/laburinthos/wiki/Binary-Tree)
- [*Randomized Kruskal's* Algorithmus](https://github.com/Siimeloni/laburinthos/wiki/Randomized-Kruskal's-Algortithmus)
- [*Origin Shift*](https://github.com/Siimeloni/laburinthos/wiki/Origin-Shift)



## Ziele
- grafische Benutzeroberfläche, die das Labyrinth darstellen soll und ein Menü zur Erstellung eines neuen Labyrinths enthält
- Labyrinthe sollen konfigurierbar sein
  - Größe
  - Algorithmus
- Ein Spieler kann das Labyrinth durchlaufen
  - färbt auf dem Weg die Pixel ein
  - Steuerung mittels Pfeiltasten bzw. WASD

### Optionale Ziele
- Animierte Generierung (das aktuelle Labyrinth wird nach jedem Schritt ausgegeben)
- blinder Spielmodus: Das Labyrinth bleibt so lange verborgen, bis der Spieler das jeweilige Feld betreten hat.
  - der Spieler sieht die Richtungen, in die er sich bewegen kann
- einstellbare Spieler- und/oder Labyrinthfarbe

## Erste Skizze der Klassen
![pUML Klassendiagramm](https://www.plantuml.com/plantuml/png/POwzJiKm38NtF4L66EuRC1IM3aW50I_W9gQrbDZ8SP7Apxj3IX2bTujEFf_pTSL0RSd9XGIb-Fi4Awf_Tzxx5oba95pVMLxnuj9zEXYBAGJpFtoFZ0ecxIGeWc6l52lSEc-8GTSdHMp10t2KJ6-OqgqkPORVzJkbYVXnfcThoI0Hot-TQwlzsvemOwZPW3JDe-Y6Vm__QLrzd4uxW-FFkSgHs3jro779wGi0)

Weitere Einträge z.B. für MAUI werden nachträglich ergänzt.


Idee nach: https://professor-l.github.io/mazes/  
Origin Shift Algorithmus: https://youtu.be/zbXKcDVV4G0?si=bKfg-ymqIdGpYTsU