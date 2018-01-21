# Installatiehandleiding

### Aanmaken databases
De configuratiedatabases voor de webapplicatie kunnen zowel op Postgres
of Oracle draaien. 

· prefix_datastorelinker


### Draaien SQL scripts
In de [database](https://github.com/B3Partners/datastorelinkerEntities/tree/master/database) folder staan de benodigde sql scripts voor zowel Postgres als Oracle:
* Postgres : [schema_export-postgres.sql](https://github.com/B3Partners/datastorelinkerEntities/blob/master/database/schema_export-postgres.sql)
* Oracle : [schema_export-oracle.sql](https://github.com/B3Partners/datastorelinkerEntities/blob/master/database/schema-export-oracle.sql)

#### Postgis
Voor postgis geldt dat dit script gedraaid moet worden tegen de database 'datastorelinker' die als owner de user 'datastorelinker' heeft:

Als user postgres:

    createdb -O datastorelinker datastorelinker
    psql -f schema_export-postgres.sql datastorelinker datastorelinker
    
Verder is het tijdens het opzetten handig om de volgende regels op te nemen in `pg_hba.conf`:

    local   datastorelinker datastorelinker                         trust
    host    datastorelinker datastorelinker 127.0.0.1/32            trust

In productie kan (moet) dat strenger ingeregeld worden.

Verder is het nodig dat de PostgreSQL JDBC driver is geinstalleerd. Download daartoe de juiste versie van https://jdbc.postgresql.org/download.html en plaats deze ergens in het Java CLASSPATH.

###  Deploy webapplicaties

* datastorelinker

Het is voldoende om het datastore linker web archive (war) op de daartoe geeigende plek te plaatsen. Voor Tomcat is dat de `webapps` folder.

###  Verder met de instellingen
Nadat de database is aangemaakt en de webapplicatie is gedeployed kunnen de instellingen worden goedgezet door de bijbehorende bestanden aan te passen en de webapplicaties te herladen via de Tomcat Manager.

### Standaard beheerder account
Na installatie is de standaard beheerder account als volgt:
* gebruiker: beheerder
* wachtwoord: beheerder

Hiermee kan worden ingelogd in de datastorelinker

### WEB-INF/users.xml 
Hierin staat het beheerder account. 

### WEB-INF/web.xml 
Hierin staan instellingen voor de webapplicatie. De url die verwijst naar kaartenbalie hoeft niet langer gebruikt te worden.

### Opstarten

Ga naar de web interface van datastore linker. Probeer in te loggen met de gebruikersnaam-wachtwoord combi voor het beheerders account (standaard `beheerder`, `beheerder`).
Er kunnen nu fouten optreden. Dan gewoon nog een keer inloggen en desnoods nog een keer inloggen. 