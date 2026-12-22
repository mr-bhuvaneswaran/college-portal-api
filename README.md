# College portal: API

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

The start of the backend for [college-portal-web](https://github.com/mr-bhuvaneswaran/college-portal-web), a student portal I built at college.

The student records are modelled: batches, departments, parents, personal and medical details, and the student who ties them together. They can be managed in Django's admin. The API endpoints were not finished.

The models are in `student/models.py`.

## Run it

Written in 2017 for Python 2.7, Django 1.11 and MySQL.

```bash
pip install "django<2" djangorestframework mysqlclient
export DJANGO_SECRET_KEY="any-long-random-text"
export DB_PASSWORD="..."
python manage.py migrate
python manage.py runserver
```
