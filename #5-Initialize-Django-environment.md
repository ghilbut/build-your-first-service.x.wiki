```bash
$ mkdir django
$ cd django
$ pipenv --python 3.8
$ pipenv add django~=3.0.3
$ django-admin startproject byfs .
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

$ rm db.sqlite3
```