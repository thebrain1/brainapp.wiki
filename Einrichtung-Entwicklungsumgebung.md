### notwendige Software installieren

#### Webserver
Da es sich um eine PHP-Webanwendung handelt, muss die Anwendung auf einem **Webserver** mit **PHP5**-Unterstützung betrieben werden. Weiterhin ist eine Datenbank notwendig (z.B. MySQL-Datenbank).

Für die lokale Entwicklung bietet sich **XAMPP** an. Auf der [offiziellen Homepage](https://www.apachefriends.org/) können die Installationsdateien heruntergerladen werden. Selbstverständlich kann auch ein eigener Webserver verwendet werden.

#### composer
Für die Installation der notwendigen Abhängigkeiten (z.B. Framework, JQuery, Bootstrap,...) ist **``composer``** zu empfehlen. Auch hier sei für die Installation auf die [offizielle Webseite](https://getcomposer.org/) verwiesen.

#### Git
Die Notwendigkeit einer **``git``**-Unterstützung zur Versionsverwaltung des Repository erklärt sich von selbst. Unter Windows kann dazu [GitHub GUI](https://github-windows.s3.amazonaws.com/GitHubSetup.exe) verwendet werden.

### Anwendung installieren und konfigurieren
#### Repository clonen
Im Hauptverzeichnis des Webservers (XAMPP: ``C:/Programme/XAMPP/htdocs``) sollte das Repository geclont werden.

    git clone https://<username>@github.com/thebrain1/brainapp.git

#### Installation mittels ``composer``
Mit ``composer`` können dann die restlichen Dateien heruntergeladen und registriert werden.

    composer update            // wenn global installiert
    php composer.phar update   // sonst

#### Parameter anpassen

Bei der Installation wird die ``parameters.yml`` automatisch angelegt und die Werte abgefragt. Nachträglich können diese unter **``app/config/parameters.yml``** angepasst werden.

Die Parameter müssen entsprechend der Laufzeitumgebung angepasst werden! 

    # app/config/parameters.yml
    parameters:
        # DATENBANK
        database_host: 127.0.0.1       
        database_port: null
        database_name: symfony
        database_user: symfony
        database_password: null
        # MAILSERVER
        mailer_transport: smtp
        mailer_host: 127.0.0.1
        mailer_user: null
        mailer_password: null
        # SECRET FÜR TOKEN
        secret: ThisTokenIsNotSoSecretChangeIt

*Sollte die parameters.yml nicht vorhanden sein, ist eine Beispieldatei unter ``app/config/parameters.yml.dist`` abgelegt.*

##### Datenbankschema aktualisieren

    php app/console doctrine:schema:update --force

übernimmt das Datenbankschema, wenn Datenbankverbindung erfolgreich hergestellt werden konnte.

#### Aktualisierung ``dev-env`` (Entwicklungsumgebung) und ``prod-env`` (Produktivumgebung)

Symfony arbeitet mit zwei Laufzeitumgebungen; für die Entwicklung wird das ``development-environment`` verwendet. U.a. wird dort bei jedem Seitenaufruf der Cache neu geschrieben, so dass Änderungen am Quellcode **sofort** wirksam werden.  Dagegen müssen in der Produktivumgebung die Assets (Bilder, JavaScript, css,...) aktualisiert und der Cache neu geschrieben werden, wenn Änderungen vorgenommen wurden. 
Um diesen Prozess zu vereinfachen, wurden zwei refresh-skripte angelegt *(je eine Shell- und eine Batch-Datei)*.

Für weiter Infos zu den verschiedenen Laufzeitumgebungen sei auf die [offizielle Dokumentation](http://symfony.com/doc/current/book/configuration.html#environments) verwiesen.

Mit Hilfe der Scripte ``refresh_dev_env.sh``(Linux) bzw. ``refresh_dev_env.bat`` (Windows) wird die **Entwicklungsumgebung** aktualisiert. 
``refresh_prod_env.sh``(Linux) bzw- ``refresh_prod_env.bat`` (Windows) aktualisieren die **Produktivumgebung**.

#### Anwendung testen

    php app/check.php

Die Anwendung ist über die URL ``http://localhost/brainapp/web/app_dev.php/`` (Entwicklungsumgebung) bzw ``http://localhost/brainapp/web/`` (Produktivumgebung) erreichbar.

### Einrichtung IDE (am Beispiel von Eclipse Mars)