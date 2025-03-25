Welcome to the ClimateNet_Homework_3-4 wiki!

# Setup nginx 

Download the Nginx `sudo apt-get install nginx`

1. Create file with your app name `sudo vim /etc/nginx/sites-available/file_name`

2. Past the code

```
server {
    server_name myapp.com;
    listen 80;
    listen [::]:80 default_server;

    location / {
        include proxy_params;
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

3. Enable the Nginx server block configuration `sudo ln -s /etc/nginx/sites-available/file_name /etc/nginx/sites-enabled/`
4. Test the Nginx configuration: `sudo nginx -t` and restart `sudo service nginx restart`
5. Commands with `systemctl` for working with services:
> `systemctl start <service>` — starts the specified service.<br/> 
> `systemctl stop <service>` — stops the specified service.<br/>
> `systemctl restart <service>` — restarts the service.<br/>
> `systemctl status <service>` — Displays the current service status.<br/>
> `systemctl enable <service>` — Enables automatic service startup at system startup.<br/>
> `systemctl disable <service>` — Disables autostart of the service.<br/>
> `systemctl is-enabled <service>` — checks if the service autostart is enabled.<br/>


# Setup Gunicorn
6. Firts you need to install gunicorn `pip3 install gunicorn`
7. Testing Gunicorn :  ```gunicorn --bind 0.0.0.0:5000 app:app```
8. Visit (http://127.0.0.1:5000) or (your IP) you should see: YourSite in your browser.
9. Now deactivate virtualenv by following command  ```deactivate```

## Create a systemd Unit File : 
10. type this command in your terminal ```sudo vim /etc/systemd/system/app.service```

```
#  specifies metadata and dependencies

Description = My_Application
After = network.target

# Tells the init system to only start this after the networking target has been reached

# We will give our regular user account ownership of the process since it owns all of the relevant files

[Service]

# Service specify the user and group under which our process will run.
User =ubuntu

# give group ownership to the www-data group so that Nginx can communicate easily with the Gunicorn processes.
Group =ubuntu

# We'll then map out the working directory and set the PATH environmental variable so that the init system knows where our the executables for the process are located (within our virtual environment).

WorkingDirectory = /home/ubuntu/YOUR-FOLDER-NAME
Environment = "PATH=/home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin"

# We'll then specify the commanded to start the service
ExecStart = /home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin/gunicorn --workers 3 --bind  0.0.0.0:5000  app:app

# This will tell systemd what to link this service to if we enable it to start at boot. We want this service to start when the regular multi-user system is up and running:

[Install]
WantedBy = multi-user.target

```
11. We can now start the Gunicorn service we created and enable it so that it starts at boot: 

```
sudo systemctl start app
sudo systemctl enable app
```



