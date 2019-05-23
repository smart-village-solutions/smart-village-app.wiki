Jeder Service der mit dem MainAppServer Daten austauschen möchte muss beim MainAppServer als Application registriert sein.
Ausnahme hiervon ist (vorerst) der JSON2GraphQL Converter. Dieser reicht die Anfragen inklusive der Authentifizierungsheader nur weiter.

## Schritt 1 - Anmeldung am MainAppServer (https://server.bad-belzig.smart-village.app/)
Neue Zugangsdaten zum MainAppServer werden vergeben über support@smart-village.app.
Die Zugangsdaten des initialen Admin-Accounts sind in den Credentials verschlüsselt gespeichert.
Der Schlüssel für die Credentials befindet sich in 1Password

## Schritt 2 - Anlegen einer Application (https://server.bad-belzig.smart-village.app/)

## Schritt 3 - Autorisieren der Application (https://server.bad-belzig.smart-village.app/)

## Schritt 4 Authorization Code und Speicherung des Refresh Tokens in dem Service

## Schritt 5 Lade Access Token und laden des DataProvider

## Schritt 6 Sende eine Anfrage an MainAppServer mit DataProvider (oder JSON2GraphQL Converter)

## Wiederholung der Schritte 5 und 6 gemäß Oauth2 Spezifikation

