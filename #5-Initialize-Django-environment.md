**Add .gitignore for python environment**

# Step 1

## Initialize Django Project

* **/bin/bash**
```bash
$ mkdir django
$ cd django
$ pipenv --python 3.8
$ pipenv add django~=3.0.3
$ pipenv run django-admin startproject byfs .
$ pipenv run ./manage.py runserver 0:8000
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 17 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

February 26, 2020 - 04:50:11
Django version 3.0.3, using settings 'byfs.settings'
Starting development server at http://0:8000/
Quit the server with CONTROL-C.

```

http://localhost:8000

## MySQL on local environment with docker-compose

* **docker-compose.yml**
```yaml
version: '3.7'
networks:
  byfs:
services:
  mysql:
    container_name: mysql
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD:-rootpw}
      - MYSQL_DATABASE=${MYSQL_DATABASE:-byfs}
      - MYSQL_USER=${MYSQL_USER:-byfs}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD:-byfspw}
    image: mysql:5.7
    networks:
      - byfs
    ports:
      - 3306:3306
      - 33060:33060
    restart: always
    volumes:
      - ./db/mysql/data:/var/lib/mysql
      - ./db/mysql/init:/docker-entrypoint-initdb.d
```

* **/bin/bash**
```bash
# Run MySQL
$ docker-compose up -d

# Stop MySQL
$ docker-compose down
```

## Change settings.py to use MySQL

* **byfs/settings.py**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': os.environ.get('BYFS_DB_DEFAULT_NAME', 'byfs'),
        'HOST': os.environ.get('BYFS_DB_DEFAULT_HOST', '127.0.0.1'),
        'PORT': os.environ.get('BYFS_DB_DEFAULT_PORT', '3306'),
        'USER': os.environ.get('BYFS_DB_DEFAULT_USER', 'byfs'),
        'PASSWORD': os.environ.get('BYFS_DB_DEFAULT_PASSWORD', 'byfspw'),
        'CONN_MAX_AGE': 60,
    }
}
```

* **/bin/bash**
```bash
# install mysqlclient
$ pipenv install mysqlclient~=1.4.6

# database migration
$ pipenv run ./manage.py makemigrations
$ pipenv run ./manage.py migrate

# setup superuser
$ pipenv run ./manage.py createsuperuser

# run server
$ pipenv run ./manage.py runserver 0:8000
```

http://localhost:8000/admin

# step 2

## Change User Model

```text
./django
    │
    ├ byfs
    ├ ...
    └ apps
        ├ __init__.py
        └ authex
            ├ __init__.py
            ├ admin.py
            ├ apps.py
            ├ forms.py
            ├ migrations.py
            │   └ __init__.py
            ├ models.py
            ├ tests.py
            └ views.py
```

* **byfs/settings.py**
```python
INSTALLED_APPS = [
    ...,
    'apps.auth',
]

...

AUTH_USER_MODEL = 'apps.auth.User'
```

# Step 3

## RDS for Development stage

## Separate Local stage and Development stage

```
<from>
settings.py

<to>
settings
  ├ __init__.py
  ├ local.py
  └ develop.py
```


# Step 3

## Install Uvicorn on pipenv environment

```bash
$ pipenv install uvicorn~=0.11.3
$ pipenv run uvicorn --host 0 byfs.asgi:application
```

## Build Docker Image

```dockerfile
ARG PYTHON_VERSION=3.8

################################################################
##
##  Build dependencies
##

FROM python:3.8-alpine AS builder

WORKDIR /app

COPY Pipfile* ./

RUN apk add --no-cache build-base \
 && pip install --no-cache-dir pipenv \
 && pipenv install --system --deploy --clear

################################################################
##
##  Create the runtime container
##

FROM python:3.8-alpine

EXPOSE 8000
WORKDIR /app

ENV USER=docker \
    GROUP=docker \
    UID=20000 \
    GID=20000 \
    HOME=/app \
    PYTHONUNBUFFERED=1

RUN addgroup --gid "${GID}" "${GROUP}" \
 && adduser --disabled-password \
            --gecos "" \
            --home "$(pwd)" \
            --ingroup "${GROUP}" \
            --no-create-home \
            --uid "${UID}" \
            "${USER}"

USER ${USER}
COPY --from=builder /usr/local/lib/python3.8/site-packages /usr/local/lib/python3.8/site-packages
COPY --from=builder /usr/local/bin/uvicorn /usr/local/bin/uvicorn
COPY --chown=${USER}:${GROUP} . .

ENTRYPOINT ["uvicorn", "--host", "0", "byfs.asgi:application"]
```

# Step ?

## Run Server

```bash
$ docker build -t byfs .
$ docker run -p 8000:8000 -it --rm byfs
```