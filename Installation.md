## Technical setup

The application is implemented using Python and [Django](https://www.djangoproject.com/). It uses modules developed within [DjangoBaseProject](https://github.com/acdh-oeaw/djangobaseproject). It also provides REST API implemented with [Django Rest Framework](https://www.django-rest-framework.org/).

## Install

1. Clone the repo
2. Create and activate virtual environment, run `pip install -r requirements.txt` 
3. Run:
* `python manage.py makemigrations --settings=vocabseditor.settings.dev`
* `python manage.py migrate --settings=vocabseditor.settings.dev`
* `python manage.py runserver --settings=vocabseditor.settings.dev`
4. SQLite database will be created automatically after running the above commands.