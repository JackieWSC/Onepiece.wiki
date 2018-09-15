# Django 2.0
### ToDo
* show multi form on same page and able to update each
  * [done - 2h] add the field in form to let view identify which form is updated


### 2.1 Command
* Create project "monitorapi"
  * ```django-admin startproject monitorapi```
* Create application "stocksapi" under the project 
  * ```python manage.py startapp stocksapi```
* Create "templates" folder
  * ```md templates```
* Create "static" folder
  * ```md static```

### 2.0 Command
```
python manage.py runserver
python manage.py shell
python manage.py check // if <1.7 - python manage.py validate
python manage.py makemigrations restaurants // if <1.7 - python manage.py sqlall restaurants
python manage.py migrate restaurants 0001 // if <1.7 - python manage.py syncdb
```

### ForeignKey
```
restaurant = models.ForeignKey(Restaurant, on_delete=models.PROTECT)
```
### Command used to check and create database
```
>> python manage.py check
System check identified no issues (0 silenced).

>> python manage.py makemigrations xxx # xxx is apps name
Migrations for 'verity':
  verity/migrations/0001_initial.py
    - Create model CaseStatus
    - Create model RefereesDetails
    - Create model RefereesMain
    - Add field main to refereesdetails
    - Add field details to casestatus

>> python manage.py migrate xxx 0001
Operations to perform:
  Apply all migrations: verity
Running migrations:
  Applying verity.0001_initial... OK
```

### SQL management
```
python manage.py sqlmigrate myapp 0001_initial
```

### Reference
* office site
  * https://docs.djangoproject.com/en/2.0/
* learning
  * https://scotch.io/tutorials/build-your-first-python-and-django-application
  * http://dokelung-blog.logdown.com/posts/220283-django-note-2-views-and-urls
  * https://github.com/twtrubiks/django-tutorial
* convert to pdf
  * https://www.codingforentrepreneurs.com/blog/html-template-to-pdf-in-django/
  * http://django-easy-pdf.readthedocs.io/en/stable/installation.html
* send the email
  * https://stackoverflow.com/questions/2457906/sending-emails-with-attachment-in-django
  * https://simpleisbetterthancomplex.com/tutorial/2016/06/13/how-to-send-email.html
  * https://sendgrid.com/docs/Integrate/Frameworks/django.html
* other
  * https://www.codementor.io/lakshminp/handling-multiple-forms-on-the-same-page-in-django-fv89t2s3j
