Step 1(install) : docker pull mcr.microsoft.com/mssql/server:2022-latest

Step 2(setup) : docker run -e "ACCEPT_EULA=Y" -e 'MSSQL_SA_PASSWORD=Dv$06#pass' -p 1433:1433 --name sql_server -v sql_data:/var/opt/mssql -d mcr.microsoft.com/mssql/server:2022-latest

Step 3(check) : docker ps

Step 4(log see up) : docker logs sql_server

Step 5 : connect to database via VS code 
