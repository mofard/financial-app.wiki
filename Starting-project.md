Welcome to the financial-app wiki!
`mkdir financial #Create a directory (like bestoon)
cd financial
touch notes.txt #to write notes about projects
virtualenv .venv  #create a virtual environment to run project
source .venv/bin/activate  #to activate virtual environment
pip install django
django-admin.py startproject financial  #start and create project
tree #check directory branches
python manage.py runserver 8009 #check if it is correct!
python manage.py startapp finweb  #create a web application
tree #to check
#*************
python manage.py makemigrations
python manage.py migrate

python manage.py createsuperuser 
`

