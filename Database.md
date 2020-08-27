To create db :
`python manage.py migrate`

Update DB:
`python manage.py makemigration`

> By running makemigrations, you’re telling Django that you’ve made some changes to your models (in this case, you’ve made new ones) and that you’d like the changes to be stored as a migration.