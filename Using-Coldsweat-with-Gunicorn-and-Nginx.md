Start with this nginx site description:

``` nginx
upstream app_server {
    server unix:/tmp/coldsweat.sock fail_timeout=0;
}
server {
    root /path/to/coldsweat/static/;
    location / { try_files $uri @coldsweat; }
    location @coldsweat {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
            proxy_redirect off;
            proxy_pass http://app_server;
    }
}
```

Add the following line to the very end of coldsweat/app.py:
``` python
app = setup_app()
```

Install Gunicorn however you wish and then run it with the following command:
``` bash
cd /path/to/coldsweat
gunicorn --bind unix:/tmp/coldsweat.sock coldsweat.app:app
```

Voila!

If you want Coldsweat to start on every server start and are using Ubuntu, put this in `/etc/init/coldsweat.conf`:

``` upstart
description "coldsweat"

start on (filesystem)
stop on runlevel [016]

respawn
console log
setuid www-data
setgid www-data
chdir /path/to/coldsweat/

exec venv/bin/gunicorn --bind unix:/tmp/coldsweat.sock coldsweat.app:app
```