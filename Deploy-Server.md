Hello!
This is the configuration for django on server with nginx & gunicorn

 1)
    Nginx file: /etc/nginx/sites-enabled/django

```
upstream app_server {
    server 127.0.0.1:9000 fail_timeout=0;
}

server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /usr/share/nginx/html;
    index index.html index.htm;

    client_max_body_size 4G;
    server_name _;

    keepalive_timeout 5;

    # Your Django project's media files - amend as required
    location /media  {
        alias /home/django/TLT/blog/media;
    }

    # your Django project's static files - amend as required
    location /static {
        alias /home/django/TLT/blog/staticcollected/;
    }

    # Proxy the static assests for the Django Admin panel


    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_pass http://app_server;
    }
}
```

2) Gunicorn file: /etc/init/gunicorn.conf

```python
  GNU nano 2.2.6                              File: /etc/init/gunicorn.conf                                                                    

description "Gunicorn daemon for Django project"

start on (local-filesystems and net-device-up IFACE=eth0)
stop on runlevel [!12345]

# If the process quits unexpectadly trigger a respawn
respawn

setuid root
setgid root
chdir /home/django/TLT/blog

exec gunicorn \
    --name=blog \
    --pythonpath=blog \
    --bind=127.0.0.1:9000 \
    --config /etc/gunicorn.d/gunicorn.py \
    blog.wsgi:application

```
