[< Back](https://bitbucket.org/RoboSupportTeam/roboteam-tactic-builder/wiki/Home)

# Getting Started #
This document explains the initial setup when first cloning the project, it will set you up for development. Next to that it will also explain how you can eventually start the development server.


## Installation ##
### Python virtual environment ###
When opening the project in pycharm you can create a new virtual environment, which is very much recommended. 

```
#!pycharm
File -> Settings
Project: roboteam-tactic-builder -> Project Interpreter
Project interpreter (dropdown) -> Show all...
Add (green +) -> Add local
Virtualenv Environment -> New environment
```

For this new environment make sure the location is set to `/home/<user>/rttsupport` and have the base interpreter point to `/usr/bin/python3.5`.



### Aliases ###
Always make sure the environment for this project is activated when working on this project, therefore it is recommended to setup some aliases for ease of use in further development.

```
#!.bashrc
alias rtts_py="source ~/venv/rttsupport/bin/activate"
alias rtts_cd="cd ~/catkin_ws/roboteam-tactic-builder/websimulator"
alias rtts="source ~/venv/rttsupport/bin/activate && cd ~/catkin_ws/roboteam-tactic-builder/websimulator"
```

### Libraries ###
Make sure all the libraries that this project depends upon are installed by running the following command from the base directory of your workspace while having the correct virtual environment activated.


```
#!terminal
pip install -r requirements.txt
```

Because this project is using channel layers with Redis, redis-server needs to be installed. Installation instructions can be found [here](https://redis.io/topics/quickstart).

## Running the server in development ##
### Redis server ###
Make sure that the redis server is running by executing:

```
#!terminal
redis-server
```

For debugging it is recommended to open a new terminal (Ctrl+Shift+T) and run:

```
#!terminal
redis-cli monitor
```

### Django server ###
Start the django server by running:

```
#!terminal
python manage.py runserver
```
This command must be ran from the home directory of the django project or optionally you can use `django-admin` by setting the DJANGO_SETTINGS_MODULE.


### Django worker(s) ###
Because this projects offloads work to a background task we need to start a worker for it. This can be done by running:

```
#!terminal
python manage.py runworker <channel names>
```