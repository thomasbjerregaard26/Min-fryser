MIT FRYSERLAGER – installationspakke

Indhold:
- index.html: selve appen
- manifest.webmanifest: gør appen installerbar
- sw.js: cache/offline shell
- icon-192.png og icon-512.png: appikoner

VIGTIGT:
Appen skal hostes på en HTTPS-adresse, før kamera og installation fungerer pålideligt.
Denne version gemmer lagerdata lokalt i browseren på den enkelte enhed. Den synkroniserer IKKE mellem flere telefoner endnu.

NEM GRATIS HOSTING MED GITHUB PAGES:
1. Opret/log ind på github.com.
2. Opret et nyt repository, fx fryserlager. Vælg Public.
3. Upload alle fem filer fra denne mappe til repository'ets rod.
4. Gå til Settings > Pages.
5. Under Build and deployment vælg Deploy from a branch.
6. Vælg branch main og folder /(root), og tryk Save.
7. Vent på at GitHub viser webadressen under Pages.
8. Åbn adressen i Safari på iPhone.
9. Tryk Del > Føj til hjemmeskærm.

På Android: Åbn adressen i Chrome > menuen ⋮ > Installer app / Føj til startskærm.

Kameraadgang:
Når du trykker Scan stregkode, skal du tillade kameraadgang. Browseren skal understøtte BarcodeDetector. Hvis scanning ikke virker i en bestemt browser, kan manuel registrering stadig bruges.
