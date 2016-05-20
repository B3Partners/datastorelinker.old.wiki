# Installatiehandleiding

### Aanmaken databases
De configuratiedatabases voor de webapplicatie kunnen zowel op Postgres
of Oracle draaien. 
· prefix_datastorelinker


### Draaien SQL scripts
In de [database](https://github.com/B3Partners/datastorelinkerEntities/tree/master/src/main/database) folder staan de benodigde sql scripts voor zowel Postgres als Oracle:
* Postgres : [schema_export-postgres.sql](https://github.com/B3Partners/datastorelinkerEntities/blob/master/src/main/database/schema_export-postgres.sql)
* Oracle : [schema_export-oracle.sql](https://github.com/B3Partners/datastorelinkerEntities/blob/master/src/main/database/schema-export-oracle.sql)


###  Deploy webapplicaties

* datastorelinker

###  Verder met de instellingen
Nadat de database is aangemaakt en de webapplicatie is gedeployed kunnen de instellingen worden goedgezet door de bijbehorende bestanden aan te passen en de webapplicaties te herladen via de Tomcat Manager.

### Standaard beheerder account
Na installatie is de standaard beheerder account als volgt:
* gebruiker: beheerder
* wachtwoord: beheerder

Hiermee kan worden ingelogd in de datastorelinker

### WEB-INF/users.xml 
Hierin staat het beheerder account. In eerste instantie probeert de 
datastorelinker in te loggen via de gebruikers die bekend zijn binnen 
kaartenbalie. Mocht dit niet lukken kijkt hij binnen deze users.xml 

### WEB-INF/web.xml 
Hierin staan instellingen voor de webapplicatie. Belangrijk is de url die verwijst naar kaartenbalie. 