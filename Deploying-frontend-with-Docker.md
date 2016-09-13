We're going to deploy frontend with docker in Linux, with app folder as docker outer data-volume and database running in a separate data-container.  

First, run postgre SQL in container:
```
$ docker run --name mir24-postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=mir24 -d postgres
```

Then start container from application root directory with data-container attached:
```
$ cd /home
$ git clone git@github.com:MIR24/frontend-server.git
$ cd frontend-server/
$ git checkout develop
$ git clone git@github.com:MIR24/database.git
$ cd database/
$ git checkout develop
$ cd ..
$ cp .env.example .env
$ sudo docker run -p 8080:80 -v "$PWD":/var/www/html -itd --link mir24-postgres --name=frontend-server barantaran/php7-tuned:dev
$ sudo docker exec -i -t frontend-server sh /var/www/html/deploy.sh
```

Now you have to setup db connection in .env file.  
Start bash inside frontend-server container:
```
$ sudo docker exec -i -t frontend-server /bin/bash
```
Check env variables:
```
$ env
```
MIR24_POSTGRES_PORT variable contains local IP and port of db instance.  
Write these values into DB_HOST and DB_PORT of Laravel .env file.

You should have frontend-server installation on http://localhost:8080.

You can connect to database via psql:
```
$ docker run -it --rm --link mir24-postgres:postgres postgres psql -h postgres -U postgres
```