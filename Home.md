Willkommen bei der Smart Village App!

Die Smart Village App ist eine Open-Source-App für ländliche Kommunen. Sie entsteht in der Brandenburger Smart-Village Modellkommune Bad Belzig, wird im Anschluss aber allen Kommunen (nicht nur in Brandenburg) als Open-Source-Lösung zu Verfügung stehen.

Hauptbestandteile sind 2 Bausteine:
* ein zentraler Server, der Daten über eine API Empfangen und Senden kann ([smart-village-app-mainserver](https://github.com/ikuseiGmbH/smart-village-app-mainserver))
* eine ReactNative App für iOS und Android für die Darstellung der Daten ([Smart-village-app-app](https://github.com/ikuseiGmbH/smart-village-app-app))

Dazu kommen weitere Services als direkte oder indirekte Datenlieferanten:
* ein CMS, Content Management System, zur direkten Eingabe von Inhalten
* ein RSS Converter, der einen beliebigen RSS Feed als Datenquelle nimmt und in einen News-Feed für den MainServer übersetzt
* einen JSON-Api-Server, der eine Alternative zur GraphQl-Api bereitstellt.
* weitere, speziell zugeschnittene Converter für externe Datenlieferanten

![Services Schema](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/image.png)

Alle Services haben jeweils ein eigenes Repository:
- [Mobile App](https://github.com/ikuseiGmbH/smart-village-app-app)
- [Main-Server](https://github.com/ikuseiGmbH/smart-village-app-mainserver)
- [JSON to GraphQL Converter](https://github.com/ikuseiGmbH/smart-village-app-converter-json2graphql)
- [CMS](https://github.com/ikuseiGmbH/smart-village-api-cms)
- [TMB Converter](https://github.com/ikuseiGmbH/smart-village-app-converter-xml2json)
- [RSS-Importer](https://github.com/ikuseiGmbH/smart-village-app-rss-importer)
- [MAZ Converter](https://github.com/ikuseiGmbH/smart-village-app-maz-converter)

Jeder Service kommuniziert per API mit anderen Diensten oder direkt mit dem MainServer.
Zur Authentifizierung dient ein Oauth2-Service der im MainServer integriert ist. Applicationen, Benutzeraccounts und Rechte werden dort zentral verwaltet. Ein weiterer Service muss sich zuerst am MainServer registrieren, bevor er die API nutzen kann. [Authentifizierung-einer-Application](https://github.com/ikuseiGmbH/smart-village-app/wiki/Authentifizierung-einer-Application).
![Admin-UI](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/Main-User-UI.png)

User Accounts werden von einem Administrator verwaltet, eine Neuanmeldung ist nur über den Administrator möglich.