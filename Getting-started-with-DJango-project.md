## Below are the steps used to be followed to create and start a DJango web application.

**Step-1: Create a new Django project in eclipse.**

• Make sure while creating the project you don’t include any special characters in the project name.

**Step-2: Migrate the project**

• Right click on the project and click on Django => migrate.

**Step-3: Change the port number from default port # 8000 to something else**

• Add the below code to change the port number in manage.py

`try:`

	`# Customizing default port number of Django server`

	`import django`

	`django.setup()`

	`from django.core.management.commands.runserver import Command as runserver`

	`runserver.default_port = "8888"`

	`# Code to customize default port number ends  `

	`from django.core.management import execute_from_command_line`

`except ImportError:`

**Step-4: Create an app in the project**

• Right click on the project and click on Django => Create application

**Step-5: Create a file urls.py in the app and create entries of mapping of the urls.**

`url(r'^$', views.root, name='root'),`

• Redirect all the URLs to the urls.py by making entry in the root urls.py 

`from django.conf.urls import include, url`
`urlpatterns = [`
    `url(r'^nlgcore/', include('nlgcore.urls')),`
`]` 

**Step-6: Create methods in Views.py for the mapping.**

•Returning just values Without rendering to template (Good for async calls)

`def getOrganizationList(request):`

    `logger.info('>> Entering root()')`

    `orgList = orgDao.getOrganizationList();`

    `logger.info('<< Exiting root()')`

    `return HttpResponse(orgList)`

•Returning to a template with values (Good for sync calls)

`def index(request):`

    `logger.info('>> Entering index()')`

    `# Getting the app List`

    `projectUIHelper = ProjectUIHelper()`

    `appList = projectUIHelper.getAppList()  `

    `supplierIntelligenceUrl = reader.readProp("SYS", "common", "supplier-intelligence-url")  `

    `template = loader.get_template('miapp/home.html')`

    `context = {`

        `'appList': appList,`

        `'supplierIntelligenceUrl' : supplierIntelligenceUrl,`
    `}`

    `logger.info('<< Exiting index()')`

    `return HttpResponse(template.render(context, request))`

**Step-7: Changes in the setting.py**

•	Add the application name in the list of installed apps installed_apps []

•	To enable logging make the following changes in settings.py

`LOG_LOCATION = os.path.join(BASE_DIR, 'logs')`

`LOGGING = {`

    `'version': 1,`

    `'disable_existing_loggers': False,`

    `'formatters': {`

        `'verbose': {`

            `'format': '%(levelname)s %(asctime)s %(module)s %(process)d %(thread)d %(message)s'`

        `},`

        `'simple': {`

            `'format': '%(levelname)s %(message)s'`

        `},`

    `},`

    `'handlers': {`

        `'file': {`

            `'level': 'INFO',`

            `'class': 'logging.handlers.RotatingFileHandler',`

            `'filename': os.path.join(LOG_LOCATION, 'nlg-core.log'),`

            `'formatter': 'verbose',`

            `'maxBytes': 1024*1024*5, # 5 MB`

            `'backupCount': 5,`

        `},`

    `},`

    `'loggers': {`

        `'django': {`

            `'handlers': ['file'],`

            `'level': 'INFO',`

            `'propagate': True,`
        `},`
    `},`
`}`

**How to use logging in python files**

`import logging`

`logger = logging.getLogger('django')`

`logger.info('>> Entering getOrganizationList()')`

`....`

`logger.info('<< Exiting getOrganizationList()')`