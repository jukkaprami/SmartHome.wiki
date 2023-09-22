# Tietokantapalvelimen asennus

Tietokantapalvelimen perusasetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo |
|----|----|
Asennushakemisto | c:\Program Files\PostgreSQL15
Datahakemisto | c:\Program Files\PostgreSQL\15\data
Pääkäyttäjätunnus| postgres
Pääkäyttäjän salasana | Q2werty
TCP Portti |5432
Locale | Finland - Finnish

| Asetus | Arvo |
|----|----|
|Installation Directory: | C:\Program Files\PostgreSQL\15
|Server Installation Directory: | C:\Program Files\PostgreSQL\15
|Data Directory: | C:\Program Files\PostgreSQL\15\data
|Database Port: | 5432
|Database Superuser: | postgres
|Operating System Account: | NT AUTHORITY\NetworkService
|Database Service: | postgresql-x64-15
|Command Line Tools Installation Directory: | C:\Program Files\PostgreSQL\15
|pgAdmin4 Installation Directory: | C:\Program Files\PostgreSQL\15\pgAdmin 4
|Stack Builder Installation Directory: | C:\Program Files\PostgreSQL\15
|Installation Log: | C:\Users\jukka\AppData\Local\Temp\install-postgresql.log

![](https://github.com/jukkaprami/SmartHome/blob/main/docs/pictures/2rbUnxUMSM.png)

## Suojausmuutokset
Windows-palomuuriin luotiin sääntö, joka sallii TCP-liikenteen porttiin 5432. Se tallennettiin nimellä PostgreSQL sisään tulevan liikenteen sääntöihin (Inbound rules).

Paikallisen lähiverkon (192.168.196.x) koneiden liikennöinti sallittiin lisäämällä ´pg_hba.conf´ -tiedostoon seuraava asetus:

´´´shell
# Allow connections from local network

| asetus | arvo |
| ---- |----| ---- | ---- |
host| all | all | 192.168.196.0/24|

[lisää PostgreSQL ohjeita](https://github.com/MikaVainio/PostgreSQL-WEB-API)