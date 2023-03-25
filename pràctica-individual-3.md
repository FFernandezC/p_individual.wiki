## Que s'ha fet en aquesta pràctica
En aquesta pràctica hem creat les opcions que han d'afectar a la partida, coses com ara el nombre de parelles de cartes a mostrar o el nivell de dificultat. Això afecta en gran part a diversos detalls de la jugabilitat.

## Apartats fets

### Pàgina del joc

#### Coses fetes
* El joc té en compte el nombre de parelles de cartes de les opcions del joc.
* El joc té en compte la dificultat introduïda que modifiquen els següents aspectes:
   * El temps que tarda a girar-se les cartes:
      * En dificultat "**easy**"   [3seg]
      * En dificultat "**normal**" [2seg]
      * En dificultat "**hard**"   [1seg]

   * La puntuació:
      * En dificultat "**easy**"   [perd 10 punts per error]
      * En dificultat "**normal**" [perd 20 punts per error]
      * En dificultat "**hard**"   [perd 40 punts per error]

* Detall extra fet:
   * Quan l'usuari fa un error, les dues cartes es mostren per 1 segon abans de tornar-se a girar.

#### Problemes trobats
* El problema ha sigut entendre com funciona la part de convertir les dades a JSON i de JSON a string per poder extreure les dades que han de compartir les opcions i el joc.
* Un altre problema ha sigut, fer que les cartes es mostrin si és un error, durant una petita quantitat de temps. Llavors vaig tenir la idea de mantenir les cartes girades utilitzant un "if" per detectar el "front". Si "front" està "false" llavors vol dir que és un error, llavors poso la segona carta girada. Després es crida un "time out" que dura un segon i torna a girar les cartes.

**IMPORTATN:** El codi està comentat pels diferents apartats.

## Conclusions
Les conclusions que tinc és, haig de vigilar l'abast dels "this" i de quin àmbit que engloba les variables. A més de tenir en compte el funcionament dels JSON.