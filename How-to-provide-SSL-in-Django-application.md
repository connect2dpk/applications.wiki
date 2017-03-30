Below are the steps for adding SSL to an application:

=> install library django-sslserver

`pip install django-sslserver`

=> Add sslserver in installed app in settings.py of django

`INSTALLED_APPS = (...`
`"sslserver",`
`...`
`)`

=> Run the django server using following command. Replace the IP address and port number with actual one.

`python manage.py runsslserver 10.10.100.100:443 --noreload `

Link: [github-django-ssl](https://github.com/teddziuba/django-sslserver)
