### 1. Installation

Getting the docker-file
```sh
wget https://raw.githubusercontent.com/Samagra-Development/deployments/master/metabase.docker-compose.yml
```

Starting up the server
```sh
docker-compose -f metabase.docker-compose.yml up -d
```

If port 3000 is opened on the server, check the Metabase installation on http://localhost:3000

#Note: It is essential that you set up the username and password immediately for the same.

### 2. Adding databases
https://www.metabase.com/docs/latest/administration-guide/01-managing-databases.html

### 3. Making dashboards public
https://www.metabase.com/docs/latest/administration-guide/12-public-links.html

