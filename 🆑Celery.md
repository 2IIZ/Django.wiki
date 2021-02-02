You actually don't need django-celery because celery support natively django.

`pip install celery `

***

Execute this to launch the tasks

`celery -A your_project beat -l info`

Execute this to see the logs

`celery -A your_project worker -l info`


***

[To have celery executed in background so you can close the console](https://stackoverflow.com/questions/57959573/celery-worker-exit-with-shell)

`celery multi start worker1 -A django-project`