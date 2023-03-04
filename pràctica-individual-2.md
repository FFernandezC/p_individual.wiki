## Que s'ha fet en aquesta pràctica
En aquesta pràctica hem donat format a les diferents pàgines del projecte utilitzant CSS. Hem donat format a la pàgina creada per nosaltres, el menú del joc i el joc en si mateix.

## Apartats fets

### Pàgina principal

#### Coses fetes
* En la pàgina principal he creat un "header" on hi ha una imatge amb títol de l'assignatura i un breu resum de que és aquest lloc web.
* He creat un menú simple utilitzant les llistes HTML (<ul><li>) i donant-li un format adequat a l'estètica de la web.
* Com la pàgina quedava una mica buida, he pensat a posar una llista de jocs a sota. En aquesta llista apareix la imatge, el títol i una breu descripció del joc. A més del botó que et porta directament al menú del joc.
* He afegit un "favicon" que apareix en la pestanya del navegador. **NOTA:** Les imatges són fetes per mi menys la imatge del "header" que és de la UOC.

#### Problemes trobats
* Un dels problemes que he tingut és amb la codificació de la plana principal de la web, ja que, estava en format ANSI en comptes de UTF-8.
* Un altre dels problemes va ser l'alineació entre el "header" i el menú, ja que volia que estiguessin junts pro amb un marge respecte de la finestra del navegador. Per solucionar-ho, he hagut de treure el "margin" del menú perquè quedes enganxat al "header".

### Menú del Joc

#### Coses fetes
* He canviat el títol del menú del joc per una imatge amb un logotip, aquest logotip es troba en "styles/resources/GameLogo.png". Està en aquest directori perquè no volia posar-la en la mateixa carpeta que les cartes, per això he creat dintre de la carpeta "styles" una carpeta de "resources".
* He modificat el format dels botons perquè tinguessin coherència amb la resta de les planes web, a més, li he afegit un efecte de llum quan passes per sobre.

#### Problemes trobats
* No em vaig adonar que havia de centrar el menú utilitzant el "grid" llavors vaig haver de modificar el codi. Com no em sortia, vaig haver de reorganitzar el codi, ja que el CSS s'utilitza tant pel menú com pel joc. Vaig posar comentaris de quin codi era d'un i de l'altre i que parts eren comunes. Després vaig poder solucionar-ho.

### Joc

#### Coses fetes
* S'ha modificat l'estética de la plana del joc per ser coherents amb la resta de pàgines web.
* He canviat el títol posant-li una emoticona d'una carta al costat (per estètica) i, s'han modificat la mida de les lletres.
* He centrat les cartes en 4 columnes utilitzant el "grid".
* El botó de "GoToMenu" l'he centrat.

#### Problemes trobats
* L'únic problema que vaig tenir va ser a l'hora de modificar el CSS que va afectar tant al menú i al joc. Vaig haver d'organitzar-ho i mirar en quins punts podia modificar el CSS per només modificar el necessari.

**IMPORTATN:** Totes les quantitats de redimensió que eren en "px" (píxels) els he canviat per "rem" en totes les planes de la web.

## Conclusions
Les conclusions que tinc és, que haig d'organitzar bé els estils i més si un CSS és utilitzat per més d'un HTML, ja que, la simple modificació de la mida d'un text pot modificar moltes pàgines. I tenir cura de la codificació perquè no hi hagi errors d'interpretació en el navegador (UTF-8).