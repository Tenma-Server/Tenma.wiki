## Installation and Configuration on Mac and Linux ##

In the future, much of the instructions below will be automated so that setup is quick and painless. 

This has been tested on Mac OSX 10.11 and Ubuntu 14.04.

#### Create the Virtual Environment ####

It is recommended to run Tenma in a Python Virtual Environment. 

1. Install Python 3.4 or greater: https://www.python.org/
2. Install Virtual Environment: `pip install virtualenv`
3. Change to the directory you want install Tenma.
4. Create your virtual environment: `virtualenv -p python3 venv`
5. Activate virtual environment: `source venv/bin/activate`

#### Install Tenma ####

6. Download the repository, unarchive it, and rename it to `tenmaserver`.
7. Copy `tenmaserver` to the `venv` directory.
8. Change into the `tenmaserver` directory.
9. Install dependencies: `pip install -r requirements.txt`

#### Create your database: ####

1. In the tenma root directory (`tenmaserver` in the example above), type `python manage.py migrate`
2. Create your user: `python manage.py createsuperuser`

#### Get running locally: ####

1. Then start your local server: `python manage.py runserver [YOUR IP ADDRESS]:8000`
	* For example: `python manage.py runserver 192.168.1.30:8000`
2. In your browser, go to `[YOUR IP ADDRESS]:8000`
	* For example: `http://192.168.1.30:8000` 