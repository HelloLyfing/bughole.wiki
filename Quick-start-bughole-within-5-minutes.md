## This wiki includes:
 1. clone project and start bughole agent
 1. setup bughole app in nginx
 1. change Xdebug config file for bughole agent

Before we continue this tutorial, please make sure that you have cloned this project into `/tmp` directory in the machine which runs nginx and php-fpm (let's call the machine `WebServer`). 

```
cd /tmp && git clone https://github.com/HelloLyfing/bughole.git
```

## 1. Start bughole agent

```
# start bughole agent in background
python /tmp/bughole/src/python_agent/agent.py > /tmp/bughole-agent.log 2>&1 & 

# check if bughole agent is ok
curl http://127.0.0.1:21734 # which should return "OK(ver:1.0)"
```

## 2. Add bughole webapp in nginx
Copy below config into nginx config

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
## 3. Change your Xdebug config as below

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

After above-mentioned config is done, we need to **reload/restart nginx and php-fpm** to make new config takes effect

OK, the bughole UI is almost there, let's change the hosts of our `WorkPC` so that we can visit bughole UI locally.

```
# please change the 127.0.0.1 to your WebServer IP
127.0.0.1 bughole-test.com
```

OK! Let's visit the bughole UI: http://bughole-test.com/bughole_ui.php, it should look like this:
![](https://raw.githubusercontent.com/HelloLyfing/bughole/master/doc/imgs/bughole-ui-init-demo.png)

As you can see, bughole UI achieves a full-featured debugging experience, which supports *One Step debugging*, and *full Contexts & Stacks view*. 

## Use bughole to debug itself
Let's try to use bughole to debug itself (the cmd transfer part).
 1. Add breakpoint. Within bughole UI, click "AddNew" button at BreakPoints block, input below info:
     - filePath: `/tmp/bughole/src/cmd_transfer.php`
     - fileLine: `3`
 2. Start listen. Click "StartListen" button at Code block. After this step, bughole agent will be ready to accept Xdebug intercept

