Diese Seite soll ein verkürztes FAQ darstellen um wichtige und nützliche Informationen bereitzustellen.

<b>Wie werden neue Standort Daten oder Events hinzugefügt?</b><br>
Innerhalb der Ordner Struktur gibt es eine Ablage für Events. Diese werden in ```src/data/map.json``` definiert.
```
[
  {
    "city": "Wiehl",
    "Federal_State_short": "NRW",
    "Federal_State_long": "Nordrhein Westphalen",
    "state": "DE",
    "postalCode": "51674",
    "bgImg": "bergisches_waldbroel-4351265.jpg",
    "locations": [
      { "Street": "Brucher Straße",
        "HouseNumber": "45",
        "LocationName": "Wiehlpark",
        "geoData": [
          {
            "lat":  51.111350  ,
            "lng": 7.488640
          }
        ],
        "event":[
          {
            "name":  "Video",
            "media": {
              "video": "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4"
            }
          },
          {
            "name": "Audio",
            "media": {
              "audio": "/sound.mp3"
            }
          },
          {
            "name": "Schwert",
            "media": {
              "mesh": "custom",
              "file": "GladiatorSword.glb"
            }
          }
        ]
      },
      { "Street": "Mühlenstraße",
        "HouseNumber": "23",
        "LocationName": "Wasser Welt",
        "geoData": [
          {
            "lat":  51.111350  ,
            "lng": 7.488640
          }
        ],
         "event":[
          {
            "name":  "Video",
            "media": {
              "video": "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4"
            }
          },
          {
            "name": "Audio",
            "media": {
              "audio": "/sound.mp3"
            }
          },
          {
            "name": "Schwert",
            "media": {
              "mesh": "custom",
              "file": "GladiatorSword.glb"
            }
          }
        ]
      }
    ]
  }
]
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

Für die bearbeitung einer Anforderung sollte immer ein Issue angelegt werden, und beim anlegen eines Branches im namen dessen sein ```feature/issuexyz_Anpassung_YZ```. Bitte wie folgt bei jeder bearbeitung vorgehen damit ein Reibungsloses pushen/commiten/mergen gewährleistet ist:
* Innerhalb des Branches bitte änderungen commiten und stagen. ``` git fetch -p ``` ``` git rebase -i origin/develop``` mit ```strg o ``` alle Commits des Branches picken und mit ``` strg x``` beenden (Bitte auf Console achten. Mit VIM sind die Befehle str x und str o hinfällig). Danach wird der rebase durchgeführt und der branch ist wieder im Head. Wenn der Branch noch nie veröffentlicht wurde bitte ein ```git push --force-with-lease```ausführen.

* Pull/Merge-Request erstellen mit folgenden Inhalt: Was wurde umgesetzt, Wie wurden die Anpassungen gemacht, Wo kann man das testen? Dann noch jemanden aus der Gruppe auswählen der den Merge/Pull-Request bearbeiten soll.

<b>Was ist beim testen/build zu beachten?</b><br>
Die Applikation muss auf einem Webserver oder GitHub Pages (nicht eingerichtet) deployt werden. Abgerufen werden kann diese dann über die Webpräsenz mit einem <b>Android</b> Smartphone. Die App kann nicht im Live Modus mit dem Laptop oder einem IOS Gerät getestet werden. Im Development Modus kann die Applikation dank https Lizenz auf im Netzwerk mit https://<ip_Adresse aus Console>/dwebtech aufgerufen und getestet werden (nur Android ab 10).

