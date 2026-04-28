1. after the extract project create db in mysql workbench
2. cretae database
3. python manage.py migrate (migrate to the project)
4. come to change DB name and password in setting.py

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'job_portal_app',
        'USER': 'root',
        'PASSWORD': 'sanjay',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}

python manage.py migrate

to run this project :
python manage.py runserver