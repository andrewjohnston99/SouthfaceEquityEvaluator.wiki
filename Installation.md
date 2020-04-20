## Introduction
The SouthfaceEquityEvaluator utilized Laravel's [Homestead](https://laravel.com/docs/7.x/homestead) development environment. Homestead includes a LEMP stack with Node, composer, and a host of other great dev software. Below you'll find all the steps for getting the project up and running!

### 1. Prepping your server
Laravel projects work best on a dedicated server. You'll need to either create or purchase one, along with a domain, in order to deploy the project. One you have your server ready to go, you should install a LEMP or LAMP stack. The choice is completely up to you and there's no right or wrong answer. As mentioned above, we used LEMP since Homestead came prepackaged with it. 

### 2. Configure your SSH setup
You'll be using git and Artisan commands to manage and deploy your project. To do this, you'll need to SSH into the machine. This keeps things secure and allows for multiple team members to safely access the project. We won't go into detail about how to set up SSH here, but if you need help Digital Ocean wrote [a great article](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-16-04) on getting everything setup. 

### 3. Installing dependencies
In order to get Laravel's dependencies installed on your server, you'll need to composer. Once logged into your sever, execute the following commands to install composer and git.
```
$ sudo apt-get update
$ sudo apt-get install git composer -y
```
Once the installation is finished, we can use git to clone the our project's repository.

### 4. Configuring Nginx
You've got everything ready to install the dependencies for your project. Now it's time to get the specific folder for your site setup. Laravel provides this [example configuration](https://laravel.com/docs/7.x/deployment) in their documentation. 
```
server {
    listen 80;
    server_name example.com;
    root /example.com/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";

    index index.html index.htm index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```
You'll need to update the first and second lines with the domain that you've created for the project. After you've edited the Nginx config, you can run the following command to make sure that there aren't any errors in the file.
```
sudo ngnix -t
```
If everything is good to go, you should get a notice that syntax is okay, and the test was successful. Restart Nginx to load the new config.
```
sudo systemctl reload nginx
```

