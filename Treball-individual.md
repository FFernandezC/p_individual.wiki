## Introducció
En aquest treball s'ha construït un joc de Memory amb un menú on es pot accedir als diferents apartats on el jugador pot establir les opcions que el vol, veure el Ranking, etc. A més, el joc es pot jugar en dues modalitats diferents.

## Descripció del disseny del joc
El **primer mode** és una partida clàssica de Memory on el jugador posa el seu nom i d'arbres, el jugador pot veure les cartes durant un temps, segons la dificultat i el nombre de cartes escollit en el menú d'opcions. El jugador anirà escollint dues cartes, si són iguals es queden amb la cara cap amunt i si són diferents, es tornen a girar i baixa la puntuació del jugador (baixa en funció de la dificultat).

El **segon mode** és una partida infinita on cada dos nivells, la dificultat s'escala. Mitjançant les opcions hi ha un apartat per escollir la dificultat inicial d'aquesta modalitat.

## Descripció de les parts més rellevants de la implementació

1. Phaser Game: Està explicat en l'apartat anterior.

2. Ranking: El ranking és una taula amb noms de jugadors i puntuacions on les dades són extretes d'un arxiu anomenat "ranking.json" on està guardada aquesta informació. Només apareixen les partides que han guanyat.

3. Options: En aquesta pàgina es pot administrar les opcions de les partides, tant el nombre de cartes, dificultat o dificultat inicial pel mode 2 del joc.

4. Load: L'arxiu "_json_" que es genera per carregar la partida és temporal. Es genera al seleccionar la partida i després, en el joc és borra l'arxiu i, també és borra la partida de l'arxiu "_json_" de "saves".

5. Exit: Amb "Vue" obre la pàgina inicial.

## Conclusions i problemes trobats
A part que és la primera vegada que utilitzo Phaser 3 i no s'avia que era de JavaScript, que era de Vue o Phaser 3 i ho varejava. La part més complicada i que ara ja entenc és el sistema que té JavaScript per guardar les dades al "**localstorage**".

A més, una de les coses més difícils ha sigut el fet de carregar la partida, ja que, tenia que dividir el codi en tres parts, és a dir. Per un costat havia de posar les dades per quant és una partida nova i l'altre per quant és una partida carregada. Com no volia repetir codi, vaig separar també el codi comú en tots dos, per aquest motiu hi ha una funció "**this.gameplay**" que és tota la jugabilitat del joc que és la mateixa en totes les modalitats.

## Parts no acabades
No he pogut acabar el treball, concretament no he fet el segon mode on el jugador ha d'anar superant nivells fins que perdi. Això és l'única part que m'ha faltat per implementar. Òbviament com que no està implementat, en Ranking i en la llista de partides guardades no apareix de quina modalitat prové.

**NOTA**: No he tancat les issues de la part que faltava per fer.