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

in the venv, Install Django :
`py -m pip install Django`

create project in the place you want : 
`django-admin startproject mysite`

Start the server : 
`python manage.py runserver`

`python manage.py runserver 192.168.0.222:8000` -> Server available for local network. IP is from your PC

_Go inside the folder project to see manage.py_

# Ubuntu 

Creating a venv on ubuntu :
`python3.8 -m venv venv-ubuntu`
https://stackoverflow.com/questions/24123150/pyvenv-3-4-returned-non-zero-exit-status-1

to activate virtualenv on ubuntu, 
download it :
`apt-get install python-virtualenv`
activate script is in the Scripts folder :
`source virtualenvironment/project_1/bin/activate`