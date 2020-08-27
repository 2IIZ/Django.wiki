Creating your App
`python manage.py startapp polls`

Adding your app to the project
settings.py 
`
INSTALLED_APPS = [
    'polls.apps.PollsConfig',
]
`

> By running makemigrations, you’re telling Django that you’ve made some changes to your models (in this case, you’ve made new ones) and that you’d like the changes to be stored as a migration.