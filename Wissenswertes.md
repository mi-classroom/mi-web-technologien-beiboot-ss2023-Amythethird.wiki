Diese Seite soll ein verkürztes FAQ darstellen um wichtige und nützliche Informationen bereitzustellen.

<b>Wie werden neue Standort Daten oder Events hinzugefügt?</b><br>
Innerhalb der Ordner Struktur gibt es eine Ablage für Events. Diese werden in ```src/data/map.json``` definiert.
```
interface Data {
  city: string;
  Federal_State_short: string;
  Federal_State_long: string;
  state: string;
  postalCode: string;
  bgImg: string;
  locations: Location[];
}
interface Location {
  Street: string;
  HouseNumber: string;
  LocationName: string;
  geoData: {
    lat: number;
    lng: number;
  }[];
  event: {
    name: string;
    media: {
      video?: string;
      audio?: string;
      mesh?: string;
      file?: string;
    };
  }[];
}
```
Wichtig ist das diese Struktur eingehalten wird, da sonst keine Daten innerhalb der Applikation angezeigt werden.

<b>Ist die App vollständig? In welchem Stagin/Mode wird die Appliaktion betrieben?</b><br>
Die App befindet sich noch in der Entwicklungs-Phase und ist aus diesem Grund nur im Development Betrieb. Das heißt die ARLebnisse sind immer am Standort des Nutzers und unabhängig von den Geo-Coordinaten des Events. Die Applikation kann aber bei Bedarf umgestellt werden so das man den Case zum Event Navigieren, mit der Wunschapplikaton Google Maps oder Apple Maps, erhält.
Dafür muss im Code nur die Stelle ```dev="true"``` auf ```false``` geändert innerhalb der ```<LocationBased dev={true}/> ```Komponente geändert werden.

<b>Wie kann ich an der App arbeiten/mitwirken?</b><br>
Das Repo kann in Absprache mit den Verantwortlichen zur Collaboration freigegeben werden. Nachdem diese Vorraussetzung erfüllt wurde kann das Repo gepullt werden. 
Im root Verzeichnis müss nun zu aller erst mit ```npm i ``` alle Dependencies/node_modules installiert werden.
Danach kann mit :
* ```npm run dev``` die Appliaktion gestartet
* ```npm run build```die Applikation gebaut 
werden. <br><br>

Für die Bearbeitung einer Anforderung sollte immer ein Issue angelegt werden. Die Branches zu diesem Issue müssen der Konvention feature/issuexyz_Anpassung_YZ folgen. Um einen Reibungslosen Git-Ablauf zu ermöglich ist folgendes zu beachten:
* Innerhalb des Branches bitte änderungen commiten und stagen. ``` git fetch -p ``` ``` git rebase -i origin/develop``` mit ```strg o ``` alle Commits des Branches picken und mit ``` strg x``` beenden (Bitte auf Console achten. Mit VIM sind die Befehle str x und str o hinfällig). Danach wird der rebase durchgeführt und der branch ist wieder im Head. Wenn der Branch noch nie veröffentlicht wurde bitte ein ```git push --force-with-lease```ausführen.<br>

Pull/Merge-Request mit folgenden Inhalt erstellen: 
* Was wurde umgesetzt? 
* Wie wurden die Anpassungen gemacht? 
* Wo kann man das testen?  
* Dann noch jemanden aus der Gruppe auswählen der den Merge/Pull-Request bearbeiten soll.

<b>Was ist beim testen/build zu beachten?</b><br>
Die Applikation muss auf einem Webserver oder GitHub Pages (nicht eingerichtet) deployt werden. Abgerufen werden kann diese dann über die Webpräsenz mit einem <b>Android</b> Smartphone. Die App kann nicht im Live Modus mit dem Laptop oder einem IOS Gerät getestet werden. Im Development Modus kann die Applikation dank self-signed HTTPS Zertifikat auch im lokalen Netzwerk mit https://<ip_Adresse aus Console>/dwebtech aufgerufen und getestet werden (nur Android ab 10). Da das Zertifikat Self-Signed ist, muss im Browser diese Zertifikat bei Start der App angenommen werden
