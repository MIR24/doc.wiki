We're going to deploy backend-server with docker in Linux, with app folder as docker outer data-volume and database running in a separate data-container.  

First, run postgre SQL in container:
```
$ docker run --name mir24-postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=mir24 -d postgres
```

Then start container from application root directory with data-container attached:
```
$ cd /home
$ git clone git@github.com:MIR24/backend-server.git
$ cd backend-server/
$ git checkout develop
$ cp .env.example .env
$ sudo docker run -p 8080:80 -v "$PWD":/var/www/html -itd --link mir24-postgres --name=backend-server barantaran/php7-tuned:dev
$ sudo docker exec -i -t backend-server sh /var/www/html/deploy-dev-only.sh
```
Now you should have backend-server installation on http://localhost:8080.

You can connect to database via psql:
```
$ docker run -it --rm --link mir24-postgres:postgres postgres psql -h postgres -U postgres
```