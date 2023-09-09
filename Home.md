Welcome to the mi-web-technologien-beiboot-ss2023-Amythethird wiki!

## Komponenten und Funktionen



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
| 2     | Für die Applikation ist zu jetzigem Zeitpunkt kein Docker Image vorgesehen. Für den Review Prozess verwenden Sie bitte den review Branch in dem sich immer der aktuellste Code befindet. Starten Sie einen PullRequest und Prüfen den Code.                                                                                                                                                                                                                                                |     |      |                                 |
| 3     | Hinzufügen von Shapes, gltf Loader für 3D Meshe´s und Audio Material bei annährung an den Marker.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Alle    |  14    |                                 |
| 4    |  Umbau der Applikation nach Design im Figma. Zusätzlich wurde die Oberfläche für die Darstellung der Location Based und Markerbased anwendung Zusammengefasst.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Alle    |   37   | Die verwendeten Frameworks sind geblieben und wurden noch ein wendig verfeinert.                           |


