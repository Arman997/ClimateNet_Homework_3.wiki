# Setup Gunicorn

1. Firts you need to install **gunicorn** `pip3 install gunicorn`<br/>
2. Inside the **nginx** config change file the line `proxy_pass http://127.0.0.1:5000;`<br/>
3. You need to add file inside you project directory **gunicorn_config.py** and add following code or just type in terminal `gunicorn app:app -w 4 -b 127.0.0.1:5000` if you add `--daemon` program start to work in background:<br/>

```sh
bind = "0.0.0.0:8000" workers = 4 timeout = 120
```
> [!NOTE]
> ### How to create a Gunicorn config file and how to make it start automatically when the server turns on

1. To create a service file type this command 

```sh
sudo vim /etc/systemd/system/**your_file_name**.service
```

2. And then copy it into your service file

```ini
[Unit]
Description = My_Application
After = network.target

[Service]
User =ubuntu
Group =ubuntu
WorkingDirectory = /home/ubuntu/YOUR-FOLDER-NAME
Environment = "PATH=/home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin"
ExecStart = /home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin/gunicorn --workers 4 --bind  0.0.0.0:5000  app:app

[Install]
WantedBy = multi-user.target
```

> [!TIP]
> ## Parsing configuration file lines<br/>

**Part 1: Unit**<br/>

```ini
Description = My_Application
After = network.target
```
- `Description` — Description of the service (purely informational line).
- `After=network.target` — Says that this service should start after the network is loaded. This is important because Gunicorn listens to a specific port (`5000`), and without the network it will not work.

**Part 2: Service**<br/>

```ini
User = ubuntu
Group = ubuntu
```

- `User = ubuntu` — Determines which user the service will be launched from (in this case, from `ubuntu`).
- `Group = ubuntu` - Specifies the group on behalf of which the service will run

```ini
WorkingDirectory = /home/ubuntu/YOUR-FOLDER-NAME
```

- `WorkingDirectory` — Specifies the working directory where your application code is located.

```ini
Environment = "PATH=/home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin"
```

- `Environment` — Defines the `PATH` environment variable, specifying the path to the Python virtual environment where Gunicorn and dependencies are installed.

```ini
ExecStart = /home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin/gunicorn --workers 4 --bind 0.0.0.0:5000 app:app
```

- `ExecStart` - Specifies the command that will be run when the service starts:
- `gunicorn` — **WSGI(Web Server Gateway Interface)** server that will process requests.
- `--workers 4` — Number of Gunicorn worker processes (4 worker processes)
- `--bind 0.0.0.0:5000` — Binds the server to all IP addresses on port `5000`.
- `app:app` — Means that Gunicorn will look for the `app` object in the `app.py` file (i.e. `app.py` contains `app = Flask(__name__)`).

**Part 3: [Install]**

```ini
WantedBy = multi-user.target
```
`WantedBy = multi-user.target` - Tells the system to start this service at boot (autostart in multi-user mode).

> [!WARNING]
> ## What can be improved and added?

**1. Automatically restart the service when it crashes**<br>
- Add the following lines to `[Service]` to make Gunicorn restart on failure:

```ini
Restart = always
RestartSec = 3
```

**2. Logging Gunicorn errors and output to files**<br/>
- You can redirect logs to a file:

```ini
StandardOutput = append:/var/log/gunicorn.log
StandardError = append:/var/log/gunicorn-error.log
```

**3. Limiting resource usage (overload protection)**<br/>

```ini
LimitNOFILE=4096  
```
- Limit on the number of open files

**4. Using sockets instead of ports (faster and safer)**
- Instead of `--bind 0.0.0.0:5000`, you can use a Unix socket:

```ini
ExecStart = /home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin/gunicorn --workers 4 --bind unix:/home/ubuntu/YOUR-FOLDER-NAME/gunicorn.sock app:app
```

- Then in the Nginx configuration you need to add:

```nginx
server {
    server_name your-domain.com;
    listen 80;
    listen [::]:80 default_server;
    
    location / {
        include proxy_params;
        proxy_pass http://unix:/home/ubuntu/YOUR-FOLDER-NAME/gunicorn.sock;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

- This will speed things up because Unix sockets are faster than TCP connections.

> [!IMPORTANT]
>## Result: Improved config

```ini
[Unit]
Description = My_Application
After = network.target

[Service]
User = ubuntu
Group = ubuntu
WorkingDirectory = /home/ubuntu/YOUR-FOLDER-NAME
Environment = "PATH=/home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin"
ExecStart = /home/ubuntu/YOUR-FOLDER-NAME/YOUR_VENV_NAME/bin/gunicorn --workers 4 --bind unix:/home/ubuntu/YOUR-FOLDER-NAME/gunicorn.sock app:app

Restart = always
RestartSec = 3
StandardOutput = append:/var/log/gunicorn.log
StandardError = append:/var/log/gunicorn-error.log
LimitNOFILE=4096

[Install]
WantedBy = multi-user.target
```

## Other commands that can help you<br/>
`ps -ax | grep gunicorn`  Kill Process `kill $(lsof -t -i:5000)`

## With this config: <br/>

- Gunicorn restarts when crashed.
- Logs are written to files and not simply lost.
- A Unix socket is used, which makes work faster and more secure.