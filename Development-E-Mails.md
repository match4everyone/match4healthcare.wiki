# Useful packages for Mails

## E-Mail Compatibility & Spamscore
**Mailtrap**
Use [Mailtrap](https://blog.mailtrap.io/) to check compatibility with mail clients and spam scores

_Additional material_:

What it can do: https://blog.mailtrap.io/mailtrap-getting-started-guide/
Setup for Django can be found here: https://blog.mailtrap.io/django-send-email/

## E-Mail Templates 
Use [django-template-email](https://github.com/vintasoftware/django-templated-email) to create HTML templated based emails with inherritances and attachments. Has nifty browser preview function

## Asynchronous E-Mail delivery
Another package [django-post_office](https://github.com/ui/django-post_office) for sending mails asynchronous using e.g Celery with some nice functions like prioritizing emails (Newsletter low priority vs Password resent high priority)