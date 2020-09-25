credits: https://lala.im/7402.html

Install the software you need:

```sh
apt -y install build-essential supervisor nginx python-certbot-nginx apache2-utils wget
systemctl start supervisor nginx
systemctl enable supervisor nginx
```

Install Go language:

```sh
wget https://golang.org/dl/go1.15.2.linux-amd64.tar.gz
tar -C /usr/local -xzf go1.15.2.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' > /etc/profile.d/golang.sh
source /etc/profile.d/golang.sh
```

Pull the project files and compile:

```sh
cd /opt
git clone https://github.com/nkanaev/yarr.git 
git clone https://github.com/nkanaev/gofeed.git 
mv gofeed yarr
cd yarr
make build_linux
```

After completion, you can see the compiled binary file in the following directory:

```
/opt/yarr/_output/linux
```

Create a new supervisor configuration file:

```
nano /etc/supervisor/conf.d/yarr.conf
```

Write the following configuration:

```
[program:yarr]
priority=1
environment=XDG_CONFIG_HOME="$HOME/.config"
directory=/opt/yarr/_output/linux
command=/opt/yarr/_output/linux/yarr -addr 127.0.0.1:7070
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/var/log/supervisor/yarr.log
```

Start yarr:

```
supervisorctl update
```

Use nginx reverse proxy to add an http authentication. Create a new nginx configuration file:

```
nano /etc/nginx/conf.d/yarr.conf
```

Write the following configuration:

```
server {
    listen       80;
    server_name  yarr.imlala.best;

    location / {
        auth_basic "Please Login";
        auth_basic_user_file htpasswd;
        proxy_pass http://127.0.0.1:7070;
    }
}
```

Use the following command to generate a htpasswd file (change `imlala` to your own username)

```sh
htpasswd -c /etc/nginx/htpasswd imlala
```

Reload nginx:

```sh
systemctl reload nginx
```

If you need SSL, use the following command to automatically configure the SSL certificate for you:

```sh
certbot --nginx --agree-tos --no-eff-email --email example@qq.com
```