# IN PROGRESS NEED TO FINISH
## all i did was copy/paste from the document, please edit to make in depth instructions (see the setting up for local hosting page for reference). - Alyssa

2.1 Populate the Database with Data From CSV File

Run the Following Custom Django Command to Populate the Database:
This command will automatically detect and load the posterior median, bird species, and grid data from CSV file into the database. You only need to run this command when uploading new data to the database.

python manage.py populate <insert name of CSV file>
2.2 Create the Initial Heatmap Raster 

Run the Following Custom Django Command to Generate the First Heatmap:
This command will generate the raster heatmap for use in map generation. You only need to run this command the first time you are running the project. Otherwise, it will run automatically when visiting the site.
 
python manage.py create_heatmap_all

2.3 Generate Initial Interactive Map
Run the Following Custom Django Command to Generate the First Web-Embedded Map:
This command will generate the web-embedded map. You only need to run this command the first time you are running the project. Otherwise, it will run automatically when visiting the site.
 
python manage.py generate_enchanted_circle_map_all

2.4 Adjusting Data Interpolation

Adjust the Sigma Value in Gaussian Smoothing:
You will need to update this value in both commands, located in the map_app/management/commands/ directory. Increasing this value increases the Gaussian smoothing effect, and decreasing this value decreases the Gaussian smoothing effect. To remove the effect entirely, set the value to 0.

generate_enchanted_circle_map_all.py
Sigma value found on line 160

generate_enchanted_circle_map.py
			Sigma value found on line 187