## Deploy STIN ERM Application

Since the app is in a subdirectory. To deploy only the ERM application, run::

`git subtree push --prefix path/to/subdirectory/ heroku master`

For example,

`git subtree push --prefix erm heroku master`

Voila!