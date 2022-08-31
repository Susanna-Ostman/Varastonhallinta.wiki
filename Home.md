# Welcome to the Varastonhallinta wiki!

https://github.com/Raision-seudun-koulutuskuntayhtyma

VSCode-python
WarehouseTools
QtUIharjoituksia
Varastonhallinta wiki
painonhallinta wiki

## Powershell skriptien salliminen

Muista antaa suoritusoikeus paikallisten skriptien suorittamiseen!

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`

# PostgreSql

Kehitysympäristön tietokantapalvelimena on **PostgreSQL Server 14** ja sen asennuspaketin lataus osoitteesta: [https://www.postgresql.org/](https://www.postgresql.org/)  
Asennushakemisto: `C:\Program FIles\PostgreSQL\14`  
Datahakemisto: `C:\Program FIles\PostgreSQL\14\data`  
Pääkäyttäjä: `postgres` salasana `Q2werty`  
TCP-porttinumero: `5432`  
Maa-asetus: `Finnish-Finland`  

![postgresql-14 5-1-windows-x64_RVnB4ldcvn](https://user-images.githubusercontent.com/111853950/187613057-cbd43059-7ecf-4100-be0e-47269d936993.png)

## Laajennukset  
* .net-tietokanta-ajuri `C:\Program Files (x86)\PostgreSQL\Npgsql`  
* PGAgent windows-käyttäjätunnus: `postgres` salasana: `Q2werty`  
* PGBouncer-hakemisto: `C:\Program Files (x86)\PgBouncer` portti: `6432`  
* pgJDBC: `C:\Program Files (x86)\PostgreSQL\pgJDBC`  
* ODBC-ajuri: `C:\Program Files\PostgreSQL\psqlODBC`
* apache-webpalvelin: `C:\Program Files (x86)\edb\pem\httpd` portti: `8080`  

![postgis_3_2_pg14_OK4o9ytpWU](https://user-images.githubusercontent.com/111853950/187628603-d238f7d0-422b-4817-b3ba-b5187f96b9fb.png)

# Kopioitu teksti

# Tietovarastot

## Linkit vanhoihin repositorioihin

| Asiakokonaisuus | Repositorio |
| --------------- | ----------- |
Kehitysympäristön asentaminen | [https://github.com/Raision-seudun-koulutuskuntayhtyma/VSCode-Python](https://github.com/Raision-seudun-koulutuskuntayhtyma/VSCode-Python)
PyQt5 käyttöliittymät | [https://github.com/TiViOpetus/QtUIharjoituksia](https://github.com/TiViOpetus/QtUIharjoituksia)
Varastonhallintaohjelman suunnittelu | [https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/wiki](https://github.com/Raision-seudun-koulutuskuntayhtyma/Varastohallinta/wiki)
Varastonhallintaohjelman työkalut | [https://github.com/Raision-seudun-koulutuskuntayhtyma/WarehouseTools](https://github.com/Raision-seudun-koulutuskuntayhtyma/WarehouseTools)
Konsolisovelluksen suunnittelu ja testaus | [https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/wiki](https://github.com/Raision-seudun-koulutuskuntayhtyma/Painonhallinta/wiki)

## PowerShell-skriptien salliminen
Jotta käyttäjä voi suorittaa paikalliseen koneeseen tallennettuja skriptejä, hänelle on annettava suoritusoikeus: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`

# PostgreSQL

Kehitysympäristön tietokantapalvelimena on **PostgreSQL server 14** ja sen asennuspaketin lataus tapahtuu osoitteesta:
[https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
* Asennushakemisto: `C:\Program Files\PostgreSQL\14`
* Datahakemisto: `C:\Program Files\PostgreSQL\14\data`
* Pääkäyttäjä: `postgres`, salasana: `Q2werty` 
* TCP-porttinumero: `5432`
* Maa-asetus: `Finnish, Finland`

```
Installation Directory: C:\Program Files\PostgreSQL\14
Server Installation Directory: C:\Program Files\PostgreSQL\14
Data Directory: C:\Program Files\PostgreSQL\14\data
Database Port: 5432
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-14
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\14
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\14\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\14
Installation Log: C:\Users\JaniL\AppData\Local\Temp\install-postgresql.log
```
## Laajennukset
* .NET-tietokanta-ajuri: `C:\Program Files (x86)\PostgreSQL\Npgsql`
* JDBC-ajuri: `C:\Program Files (x86)\PostgreSQL\pgJDBC`
* psqlODBC `C:\Program Files\PostgreSQL\psqlODBC`
* pgAgent: Windows-käyttäjätunnus `postgres` ja salasana `Q2werty`
* PgBouncer-hakemisto: `C:\Program Files (x86)\PgBouncer` ja portti `6432`
* Apache-webpalvelin: `C:\Program Files (x86)\edb\pem\httpd` portti `8080`
