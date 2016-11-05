These instructions assume you have completed the previous step in which case you are now ready to setup a homestead machine.

## Install Laravel

Once you have sshed into your vagrant machine in the command line, get into your project folder and run this command to install all the laravel components:

```
$ composer install
```
![](https://github.com/iserveu/iserveu/wiki/images/composer-install.png)

## Setup Folder Permissions

Ensure you have given the server write permissions on the storage directory:
```
sudo chmod 775 storage -R
```


Folder permissions can be a bit tricky because when you run things from the command line it defaults to your user permissions but nginx uses the www-data group. The easiest way to fix this on you development server is to use ACL and groups.

First add your user to the www-data grouop
```
sudo useradd yourusername -g www-data
```

Then add acl to the storage directory
```
sudo setfacl -Rdm g:www-data:rx storage

```

## Setup .env Variables

Copy the file .env.example to .env and edit it with any server settings that you change in the next few steps. The defaults work but do things like use Paige's testing stripe account and mailtrap server. If you want to test these things yourself you'll want to change them one day.

![](https://github.com/iserveu/iserveu/wiki/images/envfile.png)

## SMTP

The easiest way to setup SMTP is using [mailtrap.io](https://mailtrap.io/). To do so, create an account and once you're on the inboxes page open up the default inbox to find your credentials.

![](http://a.maro.xyz/SFTH7CN.png)
![](http://a.maro.xyz/KDR8Zwc.png)

Once you have found your `username` and `password`, just put them in their respective place inside the `.env` file as noted bellow.

```
MAIL_DRIVER=smtp
MAIL_HOST=mailtrap.io
MAIL_PORT=25
MAIL_USERNAME=MAILGUN_USERNAME
MAIL_PASSWORD=MAILGUN_PASSWORD
MAIL_FROM_ADDRESS=no.reply@iserveu.local
MAIL_FROM_NAME="My IserveU Install"
```

## Database

In the previous step you can see that we created a iserveu database in the homestead.yaml file. You can make sure that it's there by typing this into your command line (while ssh'd onto vagrant):

```
$ mysql -uhomestead -p
$ secret		// This is homestead's default db password
```

You'll be entered in the mysql command line you can enter in "show databases;" to see that you're there.

<pre><code>
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| iserveu              |
| mysql              |
| performance_schema |
+--------------------+
4 rows in set (0.01 sec)
</code></pre>

You can connect to the db through any interface, I've used [MySQLWorkbench](https://www.mysql.com/products/workbench/) and the config for that is as follows: 

```
SSH Hostname: 192.168.69.2:2222  
SSH Username: vagrant  
SSH Key File: ~/.ssh/private_key  
MySQL Hostname: 127.0.0.1  
MySQL Server Port: 33060  
Username: homestead  
Password: secret
```

Here is another setup in using SQLyog (My client of choice) without SSH keys.

![](https://github.com/iserveu/iserveu/wiki/images/dbms.png)


## Initialization

Once this is done, run the initialization script with the following code in your project root which will setup default permissions and content.

```
$ php artisan setup:initialize
```

![](https://github.com/iserveu/iserveu/wiki/images/initialize.png)

Often when working with the site you'll lose the default settings or admin user. You can run this command to overwrite them. If you just want to set the default settings that you haven't defined yourself you can use.

```
$ php artisan setup:defaults
```