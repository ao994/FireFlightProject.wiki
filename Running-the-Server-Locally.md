# Prerequisites
1. Make sure you have followed the instructions for [Local hosting set up instructions](https://github.com/ao994/FireFlightProject/wiki/Local-hosting-set-up-instructions)
3. Navigate in the command line, PowerShell, or Bash to the main folder of FireFlight repository on your local machine
4. Ensure your virtual environment is active by referencing step 3 of [Setting up Python Virtual Environment](https://github.com/ao994/FireFlightProject/wiki/Local-hosting-set-up-instructions#setting-up-python-virtual-environment)

# Instructions

## Run the Server
1. Run the following Django management command in the terminal(with virtual environment active):  
`python manage.py runserver`  
![run server](https://github.com/user-attachments/assets/d944dcb0-795e-4434-aff3-bdfb747fccaa)
2. The FireFlight application can now be accessed at [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your internet browser.
3. To make the server stop running, press the following keys on your keyboard while in the terminal running the server:
- Windows users: 'CTRL + C'
- Mac users: 'Cmd + C'