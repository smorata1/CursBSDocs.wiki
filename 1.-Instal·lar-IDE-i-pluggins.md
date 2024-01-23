## Visual Studio Code
* Instal·lem [Visual Studio Code](https://code.visualstudio.com/download)
* Afegim els pluggins: Bootstrap 5 i Live Server (Opcional)

![](https://github.com/smorata1/CursBSDocs/blob/master/1.png)

## Creem un projecte
* Creem una carpeta amb el nom del nostre projecte i afegim dintre tres carpetes: img, css i js.
* Des de Visual Studio obrim el nostre projecte.
* Afegim el primer fitxer al nostre projecte, al qual anomenem index.html
* A aquest fitxer escrivim una exclamació (!) i ens apareixerà una proposta de afegir una plantilla de html amb emmet, cliquem allà.
* Afegim al body algunes línies de codi per provar que tot funciona correctament:
   * `<h1>Prova</h1>`
   * `<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>`
* Si guardem i fem clic dret sobre el fitxer podem veure com ha quedat polsant en "Open with Live Server" 

## Afegir els fitxers necessaris de Bootstrap
* Anem a la pàgina de [descàrregues de Bootstrap](https://getbootstrap.com/docs/5.3/getting-started/download/) i descarreguem els fitxers de l'apartat _Compiled CSS and JS_.
* Descomprimim el fitxer i canviem el nom de les carpetes (de css a cssBS i de js a jsBS). Peguem les carpetes dintre del nostre projecte (la carpeta cssBS dintre la css i la jsBS dintre de js)
* Afegim al nostre fitxer html la referencia als recursos css i js de Bootstrap:
   * Al header afegim la línia: `<link rel="stylesheet" href="./css/cssBS/bootstrap.min.css">`
   * Al final del body: `<script src="./js/jsBS/bootstrap.bundle.min.js"></script>`