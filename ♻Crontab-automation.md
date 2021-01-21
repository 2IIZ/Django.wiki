https://pypi.org/project/django-crontab/

more explained steps : https://gutsytechster.wordpress.com/2019/06/24/how-to-setup-a-cron-job-in-django/

See results : 
`CRONJOBS = [`
    `('*/1 * * * *', 'media_api_server.cron.cronSendEmail', '>> /path/to/log/file.log')`
`]`
https://stackoverflow.com/questions/38589830/django-crontab-not-executing-test-function