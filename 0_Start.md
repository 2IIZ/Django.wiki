Welcome to the Django wiki!

-Install [Python](https://www.python.org/)
-Install [pip](https://pip.pypa.io/en/latest/installing/#installing-with-get-pip-py)

Editor : `PyCharm Pro`

Verifying django version :
`print(django.get_version())`



Creating a venv :
`mkvirtualenv venv-myvenv`

to activate virtualenv on Windows, activate script is in the Scripts folder :
`\path\to\env\Scripts\activate`

to activate virtualenv on ubuntu, 
download it :
`apt-get install python-virtualenv`
activate script is in the Scripts folder :
`source virtualenvironment/project_1/bin/activate`

in the venv, Install Django :
`py -m pip install Django`

create project in the place you want : 
`django-admin startproject mysite`

Start the server : 
`python manage.py runserver`
_Go inside the folder project to see manage.py_