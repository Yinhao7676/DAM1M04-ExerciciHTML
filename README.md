# Jay Chou · DAM1M04-ExerciciHTML

Projecte musical acadèmic en català de Yinhao Chen i Diego. Implementació assistida amb IA, amb aportacions registrades a la branca de cada integrant.

## Branca Yinhao

Part de Yinhao: identitat visual, capçalera i menú, inici, música, animacions i adaptació d'aquestes pàgines. Part de Diego: història, concerts, contacte i ampliació del peu amb les xarxes socials.

Part de Yinhao completada: base visual compartida, menú mòbil amb checkbox, portada amb fotografia, novetats i promoció del disc; discografia amb cinc àlbums, dos senzills, pestanyes radio i reproductor Spotify.

- `index.html` i `musica.html`: pàgines de Yinhao.
- `base.css`: colors, tipografia, components i menú comú.
- `pagines.css`: estils particulars d'inici i música.
- `css/base.css` i `css/pagines.css`: compatibilitat amb les rutes que ja utilitza la capçalera d'Història a la branca Diego.
- `imatges/`: recursos locals ja afegits al repositori.

## Obrir i provar

Obre la carpeta amb VS Code i utilitza Live Server sobre `index.html`. No cal instal·lar dependències ni compilar. Les fonts de Google Fonts i el reproductor extern necessiten Internet; la resta d'imatges es carrega localment.

## Integració pendent

Els enllaços a `historia.html`, `concerts.html` i `contacte.html` es resolen en integrar les pàgines de Diego. En aquesta branca no s'afegeixen ni s'editen aquests tres fitxers. El peu compartit té copyright; Diego hi completarà les xarxes segons el repartiment.

No s'ha fet merge a `main` ni s'ha actualitzat la publicació de Proxmox amb aquesta branca. La versió conjunta s'ha de provar i publicar després de revisar les dues aportacions.

La còpia de treball utilitzada és una carpeta aïllada de Codex, `outputs/JayChou-Yinhao`. La carpeta antiga de Descàrregues no s'ha sobreescrit. Per continuar des d'aquella carpeta, comprova abans que no tens canvis sense guardar i actualitza la branca Yinhao amb GitHub Desktop o Git.

## Animacions de la portada

El vinil gira, la línia SVG es dibuixa i el fons respira amb tres keyframes CSS. «Pausa l’animació» utilitza animation-play-state; «Redueix la llum» oculta el resplendor. Les seccions inferiors tenen una entrada vinculada al scroll sota @supports; si el navegador no ho suporta, el contingut es manté visible. Es respecta prefers-reduced-motion.

## Música i proves

Les pestanyes d'àlbums i senzills utilitzen radios amb el mateix name i selectors :checked. Es poden seleccionar amb clic o amb el teclat. Les targetes tenen efectes hover i els enllaços mantenen el focus visible. Les portades es carreguen localment amb text alternatiu; els noms i anys s'han contrastat amb JVR Music. Els gràfics dels dos senzills són composicions del projecte i estan identificats com a tals.

El reproductor de Spotify s'ha carregat durant la prova; també hi ha un enllaç directe al perfil per si el servei extern falla. No s'ha comprovat la reproducció d'àudio ni la disponibilitat de totes les cançons segons regió o compte.

La revisió real feta i els punts pendents es documenten a [VERIFICACIO.md](VERIFICACIO.md). Procedència d'imatges, música i tipografies a [CREDITS.md](CREDITS.md).
