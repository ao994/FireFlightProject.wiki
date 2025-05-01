# Prerequisites
1. Make sure you have followed the instructions for [Local hosting set up instructions](https://github.com/ao994/FireFlightProject/wiki/Local-hosting-set-up-instructions)
3. Navigate in command line, powershell, or bash to the main folder of FireFlight repository on your local machine
4. Ensure your virtual environment is active by referencing step 3 of [Setting up Python Virtual Environment](https://github.com/ao994/FireFlightProject/wiki/Local-hosting-set-up-instructions#setting-up-python-virtual-environment)
5. Make sure the server is running by following the instructions for [Running the Server Locally](https://github.com/ao994/FireFlightProject/wiki/Running-the-Server-Locally)

***

# Instructions

## Populate the Database with Data From CSV File

In the FireFlight folder (the main folder), using the terminal/PowerShell/command line, activate your virtual environment (see "Setting up Python Virtual Environment" Step 3 for the command to activate it). Once the virtual environment is active, follow these steps:
1. Ensure the CSV file containing the posterior median, bird species, and grid data is placed in a known directory such as `Downloads\data.csv`.
2. Run the following command to populate the database with the data:
`python manage.py populate <NAME OF CSV FILE>`
3. This command will automatically detect and load the data into your database. It may take some time, depending on the size of your CSV file.
4. You only need to run this command when uploading new data. Once the data is in the database, future updates will be handled automatically when visiting the site.

## Create the Initial Heatmap Raster

In the FireFlight folder (the main folder), using the terminal/PowerShell/command line, activate your virtual environment (see "Setting up Python Virtual Environment" Step 3 for the command to activate it). Once the virtual environment is active, follow these steps:
1. Make sure that the data has already been populated in the database (from the previous step).
2. Run the following command to generate the initial heatmap raster:
`python manage.py create_heatmap_all`
3. This will create a raster file visualizing the likelihood of bird species presence. This step is only required once; future map generations will use the existing heatmap.
4. If you want to regenerate the heatmap at any point, simply rerun this command.

## Generate the Initial Interactive Map
In the FireFlight folder (the main folder), using the terminal/PowerShell/command line, activate your virtual environment (see "Setting up Python Virtual Environment" Step 3 for the command to activate it). Once the virtual environment is active, follow these steps:
1. Make sure that the heatmap raster has already been generated (from the previous step).
2. Run the following command to generate the initial interactive map:
`python manage.py generate_enchanted_circle_map_all`
3. This will create a web-embedded map that can be included in your website. This is a one-time setup that will allow the map to display bird species data dynamically.
4. After the initial map is generated, the map will automatically refresh when the site is accessed.

## Adjusting Data Interpolation with Gaussian Smoothing
In the FireFlight folder (the main folder), using the terminal/PowerShell/command line, activate your virtual environment (see "Setting up Python Virtual Environment" Step 3 for the command to activate it). Once the virtual environment is active, follow these steps:

1. Open the files responsible for map generation in the map_app/management/commands/ directory:
`generate_enchanted_circle_map_all.py (Sigma value is on line 160)` and 
`generate_enchanted_circle_map.py (Sigma value is on line 187)`
2. Locate the Sigma value in both files.
3. Modify the Sigma value to adjust the Gaussian smoothing effect:
- Increase the value to enhance the smoothing effect, making the data points more spread out.
- Decrease the value to reduce smoothing, making the data points more concentrated.
- Set the Sigma value to 0 to remove the smoothing effect completely.
4. Save the changes and rerun the map generation command to see the new effect applied.
These changes allow you to control the smoothness and appearance of the heatmap, adjusting how the bird species data is represented visually.