```bash
$ mkdir django
$ cd django
$ pipenv --python 3.8
$ pipenv add django~=3.0.3
$ django-admin startproject byfs .
$ pipenv run ./manage.py runserver 0:8000
```