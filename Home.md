Welcome to the mi-web-technologien-beiboot-ss2023-Amythethird wiki!

## Komponenten und Funktionen
Aktuell funktioniert nur die Location Based Variante wirklich zuverlässig. Dies mag an dem verwendeten Framework oder einer falschen Konfiguration liegen. Neben einer Informationsseite zum jeweiligen Städtchen und dessen Events, können auch jetzt schon:
* Navigation zum Standort mit Google Maps oder Apple Karten
* Anzeigen eines Events : 3D Modell mit dem GLTF Loader, Abspielen von Musik und Videos 
dargestellt werden.
Die Marker Based Variante ist Stand 12.09.2023 nicht vollständig implementiert.
Um die arbeit mit dem Projekt zu erleichtern wurde React als Frontend Framework, nach dem versuch React-Native zu nutzen, für die entwicklung genutzt. Standard Komponenten wie Buttons werden hier nicht näher beschrieben.

* ```<Loader/>``` ist ein Standard loader Event bis die Applikation geladen wurde
* ```<Locations/>```ist ein Listenelement das ``` key={i} id={i} name={e.city} bg={e.bgImg} lenght={e.locations.length}``` als Props übergeben bekommt um eine Element-Kachel eines Standortes zu repräsentieren um dann auf die Informationsseite weiterzuleiten.

Pages:
* ARLebnis -> soll später den Marker Rendern
* ARLebnisse -> rendert aktuell Location Based -> Später sollen beide Funktionalitäten zusammengeführt werden
* Informations -> Stellt "relevante" Informationen zum Event dar
* Location -> Rendert die Liste von Events des Standortes wenn man über Informations auf Events clickt oder im Dev alle Events, aller Standorte wenn man auf ARLebnisse nutzen clickt.
* Homescreen und Overview stellen die zwei Startpunkte der App dar
* PokeAround ist die Übersichts Seite welche möglichkeit, Informieren oder Loslegen, man aktuell hat.




## Verwendete Module in diesem Projekt
* [React](https://react.dev/learn/start-a-new-react-project)
  * Verwendete Script-Sprache : JavaScript
  * ESLint
  * CSS/SASS Framework: Bootstrap
  * React Webcam als Kamera Modul für React Applicationen


## Entscheidungstabelle
| Issue | Probleme                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | ADR | Zeit | Entscheidung                    |
|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----|------|---------------------------------|
| 1     | Die Web-Application sollte zu begin in React-(Native) geschrieben werden. Aufgrund von immer größeren Problemen, die im zusammenhang mit Next.js standen habe ich die Applikation auf React + Vite umgestellt (siehe ADR 1 & 5). <br>Nach etlichen stunden des Implementierens des AR.Js Modul konnte gestern zumindest die Marker-Based und Location Based Variante in den Code eingebettet werden. Wenn weitere, darauf aufbauende Issues folgen, kann auch das Design angepasst werden. | Alle | 17 St. | Es kann sein das, dass Frontend-Framework noch auf ein anderes geändert wird.|
| 2     | Für die Applikation ist zu jetzigem Zeitpunkt kein Docker Image vorgesehen. Für den Review Prozess verwenden Sie bitte den review Branch in dem sich immer der aktuellste Code befindet. Starten Sie einen PullRequest und Prüfen den Code.                                                                                                                                                                                                                                                |     |      |   Merge-Requests mussten von mir approved werden, da die Teamkollegen das nicht gemacht haben. Deshalb ist das vorgehen bis heute Stand 12.09.2023 unrelevant. Auch wurde noch kein Docker initialisiert, da es für den Zweck dieser Applikation nicht von nöten ist.                            |
| 3     | Hinzufügen von Shapes, gltf Loader für 3D Meshes und Audio/Video Material bei annährung an den Marker (Location Based). Durch öffnen der Applikation im Browser im Dev oder Live Mode kann der Nutzer nun zwischen den einzelnen Events wechseln und verschiedene Medien darstellen lassen. Integration erfolgte durch/mit dem GLTF Loader bei 3D Events und den Standard funktionaliäten von ARjs bzw. Three js bei Audio und Video Events.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Alle    |  14    |                                 |
| 4    |  Umbau der Applikation nach Design im Figma. Zusätzlich wurde die Oberfläche für die Darstellung der Location Based und Markerbased anwendung teilweise Zusammengefasst. Bootstrap wurde Stand 12.09.2023 bereits in einigen, aber nicht allen Komponenten, eingesetzt. Zusätzlich erfolgt noch die bearbeitung/das überschreiben der Standard Style Variablen von Bootstrap um näher am Prototyp zu sein.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | Alle    |   37   | Die verwendeten Frameworks sind geblieben und wurden noch ein wendig verfeinert.                           |


