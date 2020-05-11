# Django Apps
Possibility of moving all the apps in to one folder (and one model) if they are related.
Hopefully solving some of the dependency issues in the models

### Material for reading

Idea behind apps: [Django Reusable Apps Doc](https://django-reusable-app-docs.readthedocs.io/en/latest/)

Tips from Door-Dash: [Medium](https://medium.com/@DoorDash/tips-for-building-high-quality-django-apps-at-scale-a5a25917b2b5)

Another huge project with Django: [sentry](https://github.com/getsentry/sentry)
Learnings from there:
* one big app only
* html templates are together ordered in (sub)directories
* models are in one folder, each one receives a single file, with Choices etc joined to classes
* they use class based views and not function based vies like we do. Each is in its own file in the "web" folder, whereafter all of them are called in a single huge url.py file and binded to the required url.
* they also use celery and have some nice system checks in place for that


Some pointers on what to avoid [Django top 10 mistaktes](https://www.toptal.com/django/django-top-10-mistakes)