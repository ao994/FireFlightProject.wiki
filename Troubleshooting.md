# Issues and Fixes:

## Database Errors:

### Is your SQL server running?

* Does the Django user have the appropriate permissions to access it?
* Are your tables named:

    ![image](https://github.com/user-attachments/assets/20daf542-5885-44e1-8d46-4a76d593af76)

<br>

### Did you do:

``python manage.py makemigrations``

``python manage.py migrate``

### After making changes to the database or models in Django?

<br>

### Do you have your database registered in the ``DATABASES`` section of settings.py?

## Populate Errors