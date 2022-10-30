## Django
`python manage.py test  --settings algorand.settings.testing --parallel=20 --keepdb`


## Docker
`docker build --tag <project_name> .` - build and name the image

`docker run --publish 8000:8000 <project_name>` - run the image by the name

`docker-compose build` - build from the `yml` file

`docker-compose run --rm sole django-admin startapp <app_name>`

`docker-compose up`

## Postgresql
`psql -d <db_name> - enter postgresql command line

`\dt`-show tables

`create database <db_name>;` - CREATE DATABASE

`create user <username> superuser;` - CREATE ROLE

`alter user <username> with password <password>;` - ALTER ROLE