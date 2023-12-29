Welcome to the Smart Village App!

The Smart Village App is an open-source application for rural communities. It is being developed in the Brandenburg Smart Village model community of Bad Belzig and will subsequently be available as an open-source solution to all communities (not only in Brandenburg).

The main components are 2 building blocks:
* central server that can receive and send data via an API ([smart-village-app-mainserver](https://github.com/ikuseiGmbH/smart-village-app-mainserver))
* ReactNative app for iOS and Android to display the data ([Smart-village-app-app](https://github.com/ikuseiGmbH/smart-village-app-app))

Additionally, there are other services as direct or indirect data suppliers:
* a CMS, Content Management System, for direct input of content
* an RSS Converter, which takes any RSS feed as a data source and translates it into a news feed for the MainServer
* a JSON-Api-Server, providing an alternative to the GraphQL-Api
* further, specially tailored converters for external data suppliers

![Services Schema](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/image.png)

Each service has its own repository:
- [Mobile App](https://github.com/ikuseiGmbH/smart-village-app-app)
- [Main-Server](https://github.com/ikuseiGmbH/smart-village-app-mainserver)
- [JSON to GraphQL Converter](https://github.com/ikuseiGmbH/smart-village-app-converter-json2graphql)
- [CMS](https://github.com/ikuseiGmbH/smart-village-api-cms)
- [TMB Converter](https://github.com/ikuseiGmbH/smart-village-app-converter-xml2json)
- [RSS-Importer](https://github.com/ikuseiGmbH/smart-village-app-rss-importer)
- [MAZ Converter](https://github.com/ikuseiGmbH/smart-village-app-maz-converter)

Jeder Service kommuniziert per API mit anderen Diensten oder direkt mit dem MainServer.
Each service communicates via API with other services or directly with the MainServer.
An Oauth2 service integrated into the MainServer is used for authentication. Applications, user accounts, and rights are centrally managed there. Another service must first register with the MainServer before it can use the API. [Authentication-of-an-Application](https://github.com/ikuseiGmbH/smart-village-app/wiki/Authentifizierung-einer-Application).
![Admin-UI](https://raw.githubusercontent.com/ikuseiGmbH/smart-village-app/master/wiki_src/Main-User-UI.png)

User accounts are managed by an administrator, and new registrations are only possible through the administrator.
