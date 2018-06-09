## This wiki includes:
 1. setup bughole app in nginx
 1. change Xdebug config file for bughole

Before we continue this tutorial, please make sure that you have cloned this project into `/tmp` directory in the machine which runs nginx and php-fpm (let's call the machine `WebServer`). 

```
cd /tmp && git clone https://github.com/HelloLyfing/bughole.git
```

## 1. Add bughole webapp in nginx. Copy below config into nginx config

```
server {
    listen 80;
    server_name bughole-test.com;

    sendfile off;
    expires 0d;

    location / {
        root /tmp/bughole/src;
    }

    location ~* \.php {
        set $root_url /tmp/bughole/src;
        # please change the fastcgi_pass according to your php-fpm config if needed
        fastcgi_pass    127.0.0.1:9001;
        include         fastcgi_params;
        fastcgi_split_path_info                 ^(.+\.php)(.*)$;
        fastcgi_param SCRIPT_FILENAME           $root_url/$fastcgi_script_name;
        fastcgi_param PATH_INFO                 $fastcgi_path_info;
    }
}
```
## 2. Change your Xdebug config as below

```
xdebug.remote_host = 127.0.0.1
xdebug.remote_port = 21733
xdebug.remote_autostart = 0

xdebug.remote_enable = 1
xdebug.remote_connect_back = 0
xdebug.remote_handler = dbgp
xdebug.remote_mode = req
xdebug.idekey = bughole
```

After above-mentioned config is done, we need to **reload/restart nginx and php-fpm**.

OK, the bughole UI is almost there, let's change the hosts of our `WorkPC` so that we can visit bughole locally.

```
# please change the 127.0.0.1 to your IP of WebServer
127.0.0.1 bughole-test.com
```

OK! Let's visit the bughole UI: http://bughole-test.com/bughole_ui.php