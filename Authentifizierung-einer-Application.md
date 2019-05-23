Jeder Service der mit dem MainAppServer Daten austauschen möchte muss beim MainAppServer als Application registriert sein.
Ausnahme hiervon ist (vorerst) der JSON2GraphQL Converter. Dieser reicht die Anfragen inklusive der Authentifizierungsheader nur weiter.

## Schritt 1 - Anmeldung am MainAppServer (https://server.bad-belzig.smart-village.app/)
Neue Zugangsdaten zum MainAppServer werden vergeben über support@smart-village.app.

Die Zugangsdaten des initialen Admin-Accounts sind in den Credentials verschlüsselt gespeichert.

`rails credentials:edit`

Der Schlüssel für die Credentials befindet sich in 1Password

Mit den Userdaten meldet man sich dann unter https://server.bad-belzig.smart-village.app/users/sign_in an

## Schritt 2 - Anlegen einer Application (https://server.bad-belzig.smart-village.app/)
Auf der Seite https://server.bad-belzig.smart-village.app/oauth/applications sind alle Applikationen für diesen User aufgelistet. Über den Button "New Application" wird eine neue App angelegt.

Auszufüllen sind hier der **Name**, der eine eindeutige Bezeichnung der verwendeten App darstellen sollte und **Redirect URI**.
Redirect URI ist hier die Webadresse auf die bei einer Autorisierung der App weitergeleitet werden soll.
Im Falle der eigenen Converter ist dies ein Endpunkt unter `oauth/confirm_access`.
Also Beispielsweise https://tmb.bad-belzig.smart-village.app/oauth/confirm_access

An diese Adresse wird dann später als URL-Parameter `code` ein OAuth `authorization_code` gesendet.

Nach dem Speichern der Application gelangt man auf eine Detailseite dieser Application. Hier sind 2 Informationen zu finden: **Application UID** und **Secret**

Diese beiden Werte sind für das Mapping der eigenen Application zum MainServer notwendig und sollten in der eigenen App gespeichert werden. In dem Fall der Smart-Village-Service-Apps werden diese Daten in den Rails Credentials gespeichert `rails credentials:edit --envirnonment production`

## Schritt 3 - Autorisieren der Application (https://server.bad-belzig.smart-village.app/)

Um eine zuvor angelegte Application freizugeben muss diese autorisiert werden. 

Voraussetzung hierfür ist, das an der ZielURL ein Service lauscht, der den OAuth Prozess dann fortsetzen kann!

Hierzu geht man auf dem MainServer über die Übersicht aller Applicationen `/oauth/applications` zu der Url einer einzelnen Application (bsp.: https://server.bad-belzig.smart-village.app/oauth/applications/1) und klickt unten auf den Button **Authorize**

## Schritt 4 Authorization Code und Speicherung des Refresh Tokens in dem Service
Aus Schritt 3 folgt, dass ein Request an die zuvor definierte Redirect URI gesendet wird. Dieser Request enthält einen Parameter `code` der OAuth-typisch den `authorization_code` beinhaltet. Bei externen Aplikationen kann dann dieser Code einmalig verwendet werden um sich ein `refresh_token`und ein `access_token` zu laden wie bei einem regulären OAuth Verfahren. 

Hier wird nun näher beschrieben, wie dieses Verfahren in den Smart-Village-Service-Apps abgebildet ist, und was hierbei eventuell zu beachten ist. Hier am Beispiel des RSS-Importers (https://rss-importer.bad-belzig.smart-village.app/)

In den Service-Rails-Apps gibt es zur Zeit eine einzige Stelle in denen Zugangsdaten gespeichert werden, da bisher jede Service-App nur genau zu einem MainServer kommuniziert. 

Die beim Anlegen der Application erhaltenen Informationen aus Schritt 2 müssen in den Credentials der App gespeichert werden: `rails credentials:edit --envirnonment production`

hier gibt es 2 Einträge `auth_server[:key]` und `auth_server[:secret]` die entsprechend mit `Application UID` und `Secret` der Main-Server Application gesetzt sein müssen.

In den Service-Rails-Apps gibt es zusätzlich einen Controller `oauth_controller` mit einer Action `confirm_access`.
Dieser ist über die Route "oauth/confirm_access" erreichbar und erwartet entweder einen :get oder einen :post request.

In diesem Controller wird der Auth-Prozess initial gestartet mit `Authentication.new.load_access_tokens(code: params[:code], grant_type: "authorization_code")`

In diesem Auth-Prozess wird eine Anfrage an den AuthServer gesendet. Die URL des Auth-Servers ist ebefalls konfiguriert in den Credentials `rails credentials:edit --envirnonment production` und sollte auf "https://server.bad-belzig.smart-village.app/" gesetzt sein.


## Schritt 5 Lade Access Token und laden des DataProvider

Durch das Starten des Auth-Prozesses in Schritt 4 mit `Authentication.new.load_access_tokens()` wird ein `access_token` und ein `refresh_token` vom Auth-Server geladen. Der `refresh_token` wird immer zuerst verwendet um sich wieder einen frischen `access_token` vom Server zu laden. Der eigentliche Request an den Server erfolgt anschließend immer mit dem `access_token` der eine Gültigkeit von ca. 10 Minuten besitzt.

Die Hilfsmethode `Authentication.new.access_token` übernimmt diese Funktion und liefert immer einen gültigen `access_token` zurück.

Zusätzlich zu dem AuthHeader soll bei jeder Übermittlung an den MainServer ein DataProvider mitgesendet werden.
Die Daten dazu werden im MainServer verwaltet und können über den Endpunkt "/data_provider" abgerufen werden.
Ein Muster dafür ist hier zu finden: `Importer.new.load_user_data`

## Schritt 6 Sende eine Anfrage an MainAppServer mit DataProvider (oder JSON2GraphQL Converter)

Anschließend können die Daten an den MainServer gesendet werden. Ein Muster hierzu ist hier zu sehen: `Importer.new.send_json_to_server`

## Wiederholung der Schritte 5 und 6 gemäß Oauth2 Spezifikation
Um weitere Daten an den Server zu schicken müssen nun lediglich die Schritte 5 und 6 in der App wiederholt werden