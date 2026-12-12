# Jay Chou · DAM1M04-ExerciciHTML

Projecte musical acadèmic en català de Yinhao Chen i Diego. Implementació assistida amb IA, amb aportacions registrades a la branca de cada integrant.

## Branca Yinhao

Part de Yinhao: identitat visual, capçalera i menú, inici, música, animacions i adaptació d'aquestes pàgines. Part de Diego: història, concerts, contacte i ampliació del peu amb les xarxes socials.

Ja hi ha la base visual compartida, el menú mòbil amb checkbox i la portada amb fotografia, novetats i promoció del disc. Música es completa en el següent pas.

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

## Animacions de la portada

El vinil gira, la línia SVG es dibuixa i el fons respira amb tres keyframes CSS. «Pausa l’animació» utilitza animation-play-state; «Redueix la llum» oculta el resplendor. Les seccions inferiors tenen una entrada vinculada al scroll sota @supports; si el navegador no ho suporta, el contingut es manté visible. Es respecta prefers-reduced-motion.
