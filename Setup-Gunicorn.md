# Setup Gunicorn

👉 1. Firts you need to install **gunicorn** `pip3 install gunicorn`<br/>
👉 2. Inside the **nginx** config change file the line `proxy_pass http://127.0.0.1:5000;`<br/>
👉 3. You need to add file inside you project directory **gunicorn_config.py** and add following code or just type in terminal `gunicorn app:app -w 4 -b 127.0.0.1:5000` if you add `--daemon` program start to work in background:<br/>

```
bind = "0.0.0.0:8000"
workers = 4
timeout = 120
```

## Other commands that can help you<br/>
`ps -ax | grep gunicorn`  Kill Process `kill $(lsof -t -i:5000)`


## how to create a Gunicorn config file and how to make it start automatically when the server turns on