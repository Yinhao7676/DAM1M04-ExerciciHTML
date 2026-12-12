# Verificació de la part de Yinhao

Revisió del 12 de desembre de 2026. Abast: `index.html`, `musica.html`, CSS compartit i recursos que fan servir aquestes pàgines. No és una verificació de les pàgines de Diego ni de la futura versió integrada.

## Comprovacions de codi

- HTML5, idioma català, viewport, title i un únic h1 a cadascuna de les dues pàgines.
- Etiquetes ben tancades, id únics, alt a les imatges, noms accessibles als controls i title al reproductor.
- Rutes locals de les imatges i estils, enllaços entre inici i música i ancles de les dues pàgines.
- Dos CSS reutilitzables, Flexbox, media queries a 1000 i 767 px, sense Grid, CSS incrustat, atributs style ni JavaScript propi.
- Tres keyframes al Hero i una entrada relacionada amb l'scroll sota @supports, amb alternativa sense animació.
- Checkbox per al menú i dos controls del Hero, radios per a les pestanyes, regles de focus i prefers-reduced-motion.

## Proves fetes al navegador

### Navegador integrat

- Inici: inspecció visual en escriptori; mesures a 360, 390 i 768 píxels CSS sense desbordament horitzontal del document.
- Menú mòbil: obertura amb clic i tancament amb la tecla espai; els cinc enllaços apareixen quan està obert i queden ocults quan es tanca.
- Hero: comprovació de l'estat checked i de l'estil computat. Pausa activa amb animation-play-state: paused; llum reduïda amb opacitat zero al resplendor.
- Música: inspecció en escriptori a 1440 píxels CSS i a 360 píxels. Les targetes passen a una columna en mòbil, sense desbordament horitzontal.
- Revisió final de Música a 768 píxels CSS: dues columnes per als àlbums i els senzills; a 360 píxels els senzills passen a una columna. Sense desbordament en aquestes dues mides.
- Pestanyes: selecció de Senzills amb clic i retorn a Àlbums amb la fletxa esquerra del teclat; només es mostra el panell corresponent.
- Reproductor Spotify carregat: apareixen el nom de Jay Chou, controls i una llista de cançons. No s'ha activat la reproducció d'àudio.

### Google Chrome

- Inspecció visual de Música i Inici en finestra d'escriptori.
- Canvi d'Àlbums a Senzills amb clic i navegació de Música a Inici.

S'han utilitzat dues interfícies de navegador (integrat i Chrome). No s'ha fet una prova amb Firefox, Safari ni un dispositiu tàctil físic. Els gestos tàctils reals i la preferència de moviment reduït del sistema no s'han activat durant la prova; aquesta última s'ha revisat al CSS.

## Pendent abans d'entregar el projecte conjunt

- Integrar i revisar `historia.html`, `concerts.html` i `contacte.html` de Diego. En la branca Yinhao, aquests tres destins encara no tenen pàgina.
- Completar el peu amb les quatre xarxes socials segons el repartiment amb Diego, i repetir la capçalera i el peu definitius a les cinc pàgines.
- Comprovar carrusel, filtres, formulari i adaptació de les pàgines de Diego. No s'han implementat ni provat en aquesta branca.
- Revisar les dues aportacions mitjançant Pull Requests, resoldre els conflictes d'integració i fer el merge a main.
- Publicar i comprovar la versió conjunta a Proxmox. La web que ja hi ha publicada no s'ha substituït amb aquests canvis.
- La reproducció externa d'àudio, els serveis de Google Fonts i l'accés a enllaços externs depenen de la connexió i dels seus proveïdors.
