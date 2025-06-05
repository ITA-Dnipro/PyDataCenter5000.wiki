# Controller part
First of all lets go to our Django app. Pull the latest changes on develop
```
git switch develop

git pull
``` 
Now we just need to run it. So go to `cd .\pydata_center\` and run the next command
```python
python manage.py runserver 0.0.0.0:8000
```
It will get access to VM to use our controller with Ip address
# Agent part
Start your VM and enter the project root. Make sure to `git switch develop` and `git pull` to get the latest changes.
Go to `cd agents`
After that create a .env where we specify everything that we need to connect to controller.
## env.example
```
USERNAME=your_username_from_VM
PASSWORD=your_password_from_VM
CONTROLLER_IP=ip_of_your_controller
CONTROLLER_PORT=port_where_Django_app_running
```
You can get your ip by running `ipconfig` in terminal.
When this all set we can now run our script and test if everything is working.
```python
python dev/controller_status_responses.py
```
The logs you can see in agents.log
