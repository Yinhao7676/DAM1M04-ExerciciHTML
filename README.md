# Jay Chou · DAM1M04-ExerciciHTML

Reconstrucció en curs de la part de Yinhao, amb assistència d’IA, a la branca Yinhao. Els commits anteriors es conserven.

## Pas 1: estructura i metadades

Les pàgines index.html i musica.html tenen idioma català, codificació UTF-8, viewport, títols propis i descripció. Enllacen els dos CSS externs i les fonts DM Sans i Barlow Condensed de Google Fonts; la marca SVG local s’utilitza com a favicon.

El contingut encara és bàsic. Els colors, la tipografia aplicada, la navegació, les seccions i les animacions s’afegiran en passos posteriors. Els CSS només tenen comentaris de preparació.

## Repartiment

Yinhao: identitat visual, capçalera i menú, inici, música, animacions i adaptació d’aquestes pàgines. Diego: història, concerts, contacte i ampliació del peu amb xarxes socials. Aquesta reconstrucció no modifica les pàgines ni la branca de Diego.

No s’ha fet merge a main ni publicació a Proxmox. La versió conjunta s’integrarà i es provarà més endavant.

## Comprovació d’aquest pas

Comprovació estàtica dels metadades, un h1 per pàgina, existència dels CSS i del favicon. Encara no s’ha fet una verificació visual d’aquesta reconstrucció. Les fonts externes necessiten Internet.

## Pas 2: identitat visual

Afegits colors compartits, tipografia, contenidor centrat, estils dels títols i botons, hover i focus visible. La capçalera i el menú encara estan pendents. S’ha comprovat l’equilibri de claus del CSS i l’absència de Grid i estils interns.

## Pas 3: capçalera i navegació

Afegits marca local, cinc enllaços, pàgina actual amb aria-current, capçalera sticky, enllaç per saltar al contingut i copyright mínim. Els h1 són ara dins del main. Comprovació estàtica de cinc enllaços, un h1 i una pàgina actual per document. El menú mòbil i les pàgines de Diego continuen pendents.

## Pas 4: menú mòbil

Afegits checkbox accessible, etiqueta Menú, desplegament amb :checked, focus visible, transicions i adaptació comuna a 1000 i 767 píxels. La preferència de moviment reduït desactiva transicions. Els fitxers css/base.css i css/pagines.css importen els estils arrel per compatibilitat amb les rutes de Diego. El verificador estàtic de la fase 1 comprova controls, etiquetes, navegació, recursos i regles responsive; la prova visual queda pendent.

## Pas 5: portada estàtica

Afegits eslògan, presentació, fotografia local amb alt i botó cap a Música. El hero utilitza dues columnes Flex en escriptori i una columna sota 768 píxels. Les dimensions HTML de la fotografia reflecteixen el fitxer original; CSS en retalla el marc amb object-fit. Sense animacions ni controls en aquest pas. Comprovació estàtica de recursos i enllaços; prova visual pendent.

## Pas 6: àlbum destacat

Afegida la secció Children of the Sun amb portada local, resum, fitxa oficial i botó a Música. La portada i el text comparteixen una fila Flex en escriptori i s’apilen en mòbil. El segon botó del hero apunta a aquesta nova ancla. Fonts i crèdits utilitzats documentats a CREDITS.md. Comprovació estàtica superada; verificació visual pendent.

## Pas 7: novetats

Afegides dues targetes amb número, títol, resum i enllaç a Música. Flex-wrap permet que saltin de línia quan falta espai; en mòbil es redueix el padding. Les ancles internes de Música s’afegiran quan existeixin els seus destins. Recursos, estructura i enllaços locals comprovats estàticament; prova visual pendent.

## Pas 8: animacions i controls

Afegits vinil, resplendor i ona SVG amb tres keyframes, controls per pausar el moviment i reduir la llum, i entrada de seccions vinculada a l’scroll sota @supports. La pausa utilitza animation-play-state i es respecta prefers-reduced-motion. Verificador estàtic de fase 2 superat; les proves visuals es documenten només quan es fan.

Prova real del pas 8 al navegador integrat: el control de pausa deixa el vinil en estat paused; el control de llum porta l’opacitat del resplendor a zero. Les imatges carreguen i el document no desborda horitzontalment en la mida d’escriptori utilitzada.

## Pas 9: primera discografia

Afegits introducció de Música i tres àlbums amb portada local, alt, nom, any, descripció i fitxa oficial. Flex reparteix les targetes en tres, dues o una columna segons l’amplada; hover i focus disponibles, transicions reduïdes amb la preferència del sistema. Les ancles cap a discografia ja tenen destí. Comprovació estàtica superada; la resta d’àlbums, les pestanyes i el reproductor arriben als passos següents.

## Pas 10: àlbums i senzills

Completats cinc àlbums i dos senzills amb pestanyes radio, mateix name i selectors :checked. Només es mostra el panell seleccionat; focus visible i transicions reduïdes. Els gràfics dels senzills estan identificats com a composicions del projecte. Verificació estàtica de set targetes, estructura i recursos superada; la prova de clic i teclat es registra després de fer-la.

Prova real del pas 10 al navegador integrat: clic a Senzills mostra aquest panell i oculta Àlbums; fletxa esquerra sobre el radio retorna a Àlbums i oculta Senzills.

## Pas 11: escolta

Afegits iframe de Spotify amb title accessible, càrrega diferida i enllaç alternatiu al perfil. La secció utilitza Flex i s’apila en mòbil. Les ancles del botó de Música i de la notícia d’Inici apunten al reproductor existent. Verificador estàtic complet de fase 3 superat; la reproducció d’àudio no es dona per comprovada.

Prova real del pas 11 al navegador integrat: Spotify carrega Jay Chou, controls i llista de cançons. No s’ha activat àudio. A 324 píxels CSS, el contenidor del reproductor passa a columna i no hi ha desbordament horitzontal del document.
