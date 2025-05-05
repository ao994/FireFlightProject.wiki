# Issues and Fixes:

## Database Errors:

### Is your SQL server running?

* Does the Django user have the appropriate permissions to access it?
* Are your tables named:

    ![image](https://github.com/user-attachments/assets/20daf542-5885-44e1-8d46-4a76d593af76)

### Did you do:

`python manage.py makemigrations`

`python manage.py migrate`

### After making changes to the database or models in Django?

### Do you have your database registered in the ``DATABASES`` section of settings.py?

## Populate Errors

### Did you follow the proper syntax?

`python manage.py populate <insert name of csv file>`

### Are the headers and data of the CSV in the proper format?
* Note: If the official format has changed, the conditions populate checks for must be updated.

# Map Generation Command Errors:

### Does the data you are trying to use exist in the database?

# Map Not Generating on Website:

### Is the page still loading?
* If it has been less than a minute or two, wait longer for it to load.

### Are you connected to the internet?
* This is necessary for loading in the basemap.

# Library Not Being Recognized by Python:

### Have you activated your virtual environment(venv)?

### Did you run:

`pip install -r requirements.txt`

### After getting the latest version of the code?
* This is necessary to update your Python dependencies to the latest version.

# Filtering Not Shown in Exported CSV:

### Did you press the update button below the map before exporting the data?

# settings.py Not Being Found:

### Make sure there is copy of settings.py in both the main FireFlight folder, and within the mysite folder.
