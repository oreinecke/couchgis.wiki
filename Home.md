Installationsanleitung für Windows
----------------------------------

1. CouchDB installieren:
  - <http://couchdb.apache.org/#download>
  - wahrscheinlich auf _Windows (x86)_ klicken,
  - dann den vorgeschlagenen mirror ganz oben anklicken und Datei speichern,
  - beim Installer immer auf _next_ drücken, **aber**
  - CouchDB **nicht** als permanenten Dienst installieren.
  ![](https://github.com/oreinecke/couchgis/wiki/Clipboard01.gif)

3. CouchDB starten:
  - Startmenü &rArr; Programme &rArr; Apache CouchDB &rArr; Start CouchDB.

2. Futon im Browser aufrufen:
  - Startmenü &rArr; Programme &rArr; Apache CouchDB &rArr; Futon (CouchDB web interface).

4. Aktuellen Datenbestand vom LSH laden:
  - **sicherstellen, daß für den Internetzugang _kein_ Proxy benötigt wird,**
  - im Futon rechts auf _Replicator_ klicken
  - links _Replicate changes from:_ &rArr; _Remote database:_ auswählen,
  - ins Adressfeld `http://BENUTZER:KENNWORT@lsh1908.selfhost.eu:5984/master` eingeben,
  - rechts _to:_ &rArr; _Local database:_ auswählen,
  - `master` als Datenbanknamen eingeben,
  - auf _Replicate_ klicken.
  [![](https://github.com/oreinecke/couchgis/wiki/Clipboard02.gif)](https://github.com/oreinecke/couchgis/wiki/Clipboard02.gif)

5. Karte aufrufen:
  - <http://localhost:5984/master/_design/couchgis-v1.2.0-exp/index.html>
  - im Menü auf _map.html_ klicken und erst mal ganz lange warten; CouchDB muß ganz am Anfang die Inhalte aller Textfelder     indizieren, damit diese später zum Nachschlagen benutzt werden können.

6. (optional) Nachgucken, wie weit CouchDB mit der Indizierung ist:
  - <http://localhost:5984/_utils/status.html>
  - oder im Futon rechts auf _Status_ klicken.

7. Datenbestand vom LSH laden **über HTTP-Proxy der HTW-Dresden**:
  - im Futon links oben auf *_replicator* klicken,
  ![](https://github.com/oreinecke/couchgis/wiki/Clipboard03.gif)
  - links oben auf _New Document_,

  ![](https://github.com/oreinecke/couchgis/wiki/Clipboard04.gif)
  - rechts oben auf die Registerkarte _Source_,
  - doppelt auf irgendeine Stelle im beigeunterlegten Source-Fenster,
  - folgenden Schnipsel kopieren und anstelle des alten Texts einfügen:
```json
{"source":"http://BENUTZER:KENNWORT@lsh1908.selfhost.eu:5984/master",
"proxy":"http://www-cache.htw-dresden.de:3128","create_target":true,
"target":"master","continuous":true,"user_ctx":{"roles":["_admin"]}}
```
  - rechts oben auf die Registerkarte _Fields_ klicken,
  ![](https://github.com/oreinecke/couchgis/wiki/Clipboard05.gif)
  - rechts neben _source_ doppelt auf meinen Platzhalter klicken und Benutzername/Kennwort eintragen,
  - links oben auf _Save Document_ klicken,
  - nach 10s die Seite neu laden; wenn alles glatt läuft, sollte _triggered_ oder _completed_ als *_replication_state* zu lesen sein.
  ![](https://github.com/oreinecke/couchgis/wiki/Clipboard07.gif)