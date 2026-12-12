# Verificació de la reconstrucció de Yinhao

12 de desembre de 2026. Abast: Inici, Música i estils compartits. Aquest registre correspon a la reconstrucció actual, sense reutilitzar com a noves les proves de la implementació retirada.

## Codi i recursos

- Verificador estàtic complet: HTML5, idioma, viewport, title i un h1 per document principal; etiquetes tancades, id únics, alt i recursos locals.
- Cinc enllaços de navegació, aria-current i etiquetes dels controls; cinc àlbums i dos senzills amb radios, iframe amb title.
- CSS extern, claus equilibrades, Flexbox sense Grid, sense scripts propis, style ni gestors d’esdeveniments interns.
- Keyframes, animation-play-state, @supports per a scroll-driven animation i prefers-reduced-motion revisats al codi.
- git diff --check sense errors. Ancles entre Inici i Música comprovades contra els documents de destí.

## Proves reals al navegador integrat

- Pas 8: pausa marcada deixa el vinil en animation-play-state: paused. Reduir llum porta l’opacitat del resplendor a zero. Imatges carregades i sense desbordament horitzontal en l’escriptori utilitzat.
- Pas 10: clic a Senzills mostra aquest panell i oculta Àlbums; fletxa esquerra al radio retorna a Àlbums i oculta Senzills.
- Pas 11: Spotify carrega Jay Chou, controls i llista de cançons. No s’ha reproduït àudio. A 324 píxels CSS, la secció passa a columna i no desborda horitzontalment.
- Revisió final d’Inici: captura visual a 390 i 1440 píxels CSS. Mesures a 390, 768 i 1440 sense desbordament horitzontal. Les imatges locals carreguen.
- Menú mòbil: clic obre el menú i mostra cinc enllaços; espai el tanca, amb checkbox desmarcat i visibility: hidden.
- Revisió final de Música: captura visual a 1440 i 360 píxels CSS. Mesures a 1440, 768 i 360 sense desbordament horitzontal; targetes de 336 píxels a 768 i 305 píxels a 360. Les cinc portades carreguen en arribar a la discografia.

## Límits i pendents

- Aquesta reconstrucció s’ha provat al navegador integrat. Falta repetir les proves en un segon navegador independent; no s’afirma una prova actual a Chrome, Firefox o Safari.
- No s’ha utilitzat dispositiu tàctil real ni s’ha activat moviment reduït del sistema; aquesta preferència s’ha comprovat al CSS.
- Fonts i reproductor depenen de serveis externs. Àudio, restriccions de compte o regió i tots els destins externs no s’han provat.
- Història, Concerts, Contacte, xarxes socials del peu i proves de Diego queden pendents de la seva aportació i integració. Els seus tres enllaços encara no tenen pàgina en aquesta branca.
- Falten revisió conjunta, Pull Requests, merge i publicació a Proxmox. No s’ha fet cap deploy d’aquesta reconstrucció.
