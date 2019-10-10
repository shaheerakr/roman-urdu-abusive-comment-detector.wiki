## Creating a virtual enviroment
* install virtualenv from pip
``
pip install virtualenv
``
* create virtual enviroment using virtualenv: 
``
virtualenv env
``
* activate the virtualenv
* if you are using ubuntu
```
source env/bin/activate
```
* if you are using windows
```
env/scripts/activate
```
* install all the required packages into virtual enviroment using pip
in my case
```
pip install flask numpy pandas pickle-mixin tensorflow keras genism gunicorn
```
you should install gunicorn as we will use this for deployment
## Create git local repository
* initialize the repository using git
``
git init
``
* Create a .gitignore file in the repository, .gitignore should contain 
```
env
```
you can more folders or files that you want to ignore
* Create a Procfile in the same directory for heroku, Procfile should contain
```
web: gunicorn <name of the .py file you need to run for web-app>:app
```
in my case
```
web: gunicorn app:app
```
**Make sure you name Procfile correctly it should be exactly in same case and spelling**
* create ``requirements.txt`` file using ``pip freeze >requirements.txt``
* commit changes to git
```
git add .
git commmit -m"message"
```
## login to heroku
* install heroku using ``sudo snap install heroku --classic``
* then login to heroku using ``heroku login``
## Create heroku app
* create heroku app using ``heroku create``
* push it on heroku using ``git push heroku master``
* if your app successfully compiles it will run on a url provided by heroku