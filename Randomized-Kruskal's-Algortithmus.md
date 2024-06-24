Der Algorithmus wurde von Joseph Kruskal entwickelt und wird verwendet, um zusammenhängende, ungerichtete Graphen zu erstellen. Die Kantengewichtete Eigenschaften werden hier vernachlässigt, da der Algorithmus auf einem regelmäßigen Gitter angewandt wird. 

Der Algorithmus basiert darauf, dass miteinander verknüpfte Knoten zur gleichen Menge gehören. Werden zwei Knoten verbunden werden ihre Mengen vereint.

## Ablauf
Begonnen wird mit einem Gitter aus unverknüpften Knoten.
1. Wähle aus allen möglichen Verbindungen eine aus und entferne sie aus der Menge aller möglichen Verbindungen.
2. Überprüfe ob die beiden Knoten zur gleichen Menge gehören.
   - wenn ja, bleibt die Verbindung eine Wand, **weiter mit 1**
   - wenn nein, wird ein Weg zwischen den Knoten erstellt
3. Erstelle einen Weg zwischen den benachbarten Knoten
4. Vereine die Mengen der Knoten
5. **weiter mit 1**, außer die Menge der möglichen Verbindungen ist leer