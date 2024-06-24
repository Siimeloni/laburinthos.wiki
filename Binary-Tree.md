Der Algorithmus des **Binary Tree** funktioniert folgender Maßen:
Für jede Zelle im Grid wird zufällig entschieden ob ein Weg in Nord- oder West-Richtung erstellt werden soll. 
Auf diese Weise fächern sich die möglichen Wege von der rechten unteren Ecke zur linken oberen Ecke auf. 

## Ablauf
Begonnen wird mit einem Gitter aus unverknüpften Knoten.
1. es wird in der rechten unteren Ecke begonnen (beispielsweise)
2. für jede Zelle wird per Zufall entschieden ob Richtung Norden oder Westen ein Weg gesetzt werden soll
3. der Reihe Nach werden so alle Zellen abgegangen 