Jeder (Micro-)Service besitzt seinen eigenen Tech-Stack. Daher ist in jedem Repository ein Dockerfile (mit [Docker Compose](https://docs.docker.com/compose/)) welches alle notwendigen Abhängigkeiten zur Verfügung stellen sollte.

Die einzelnen Service bestehen aus kleinen API-Only `RubyOnRails` Apps. Diese können alternativ auch klassisch mit `bundle install` und `rails s` gestartet werden.

Der MainServer verwendet als Datenbank Basis eine `Mysql` Datenbank. Die restlichen Services basieren auf einer `Postgres` Datenbank.

In jedem Service gibt es im Verzeichnis `/config` verschlüsselte `credentials.yml.enc`.
Beispielinhalte dazu sind in der `/config/credentials.yml.tmpl` zu finden.

Mit `rails credentials:edit` können diese Dateien bearbeitet werden, den passenden `/config/master.key` vorrausgesetzt.

