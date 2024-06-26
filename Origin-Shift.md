Origin basiert auf der Veränderung von Pointern um ein perfektes Labyrinth zu verändern, die Eigenschaften eines perfekten Labyrinths beizubehalten. Jeder Knoten des Labyrinths zeigt in eine von 4 Richtungen oder nirgends hin. Der Knoten ohne Richtung ist der **Origin**.

Folgt man der Richtung der Pointer von einem Knoten zum nächten, erreicht man immer den Origin, unabhängig von welchem Knoten man startet.

## Ablauf
1. Erstelle ein initiales Labyrinth
   - alle Pointer zeigen nach rechts, außer in der letzten Spalte
   - die Pointer der letzten Spalte zeigen nach unten
   - der letzte Knoten unten rechts zeigt in keine Richtung (Origin)
2. wähle eine zufällige Richtung vom Origin aus
3. Zeige vom aktuellen Origin auf diesen Knoten und mache ihn anschließend zum neuen Origin
4. entferne den Pointer vom Origin
5. weiter mit 2

Der Algorithmus besitzt kein Abbruchkriterium und kann beliebig oft durchlaufen werden. Theoretisch kann sich das Labyrinth auch während der Verwendung verändern.

nach [CaptainLuma auf Youtube](https://youtu.be/zbXKcDVV4G0?si=bKfg-ymqIdGpYTsU)