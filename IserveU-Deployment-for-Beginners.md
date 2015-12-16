### Deploying a local version of IserveU (with VirtualBox and Ubuntu)

**Before you get started, you may want to learn a bit more about the tools we'll be using to get IserveU to work:**

[Virtual Machines](http://www.howtogeek.com/196060/beginner-geek-how-to-create-and-use-virtual-machines/)

[Virtual Hosts](https://www.digitalocean.com/community/tutorials/how-to-set-up-apache-virtual-hosts-on-ubuntu-14-04-lts)

[MySQL and Databases](http://www.thesitewizard.com/faqs/what-is-mysql-database.shtml)

**Let's get started by setting up our development environment**

Install VirtualBox 
https://www.virtualbox.org/

Download an .iso of Ubuntu 14.04.3 LTS
http://www.ubuntu.com/download/desktop

Create a new virtual machine, selecting the Ubuntu .iso to boot from. Make sure to allocate at least 10GB of virtual hard drive space.

Once your virtual machine is running, if it’s locked at a low screen resolution go to Devices > Insert Guest Additions CD Image in the virtual machine toolbar options.

Proceed through the installer in Ubuntu

Restart your virtual machine

**You should now have a working, usable copy of Ubuntu running inside your virtual machine**

**Now, let's get the source files for IserveU installed on our computer**

Update apt-get

	$ sudo apt-get update

[Create a Github Account](https://github.com/join)

Install git on you system

	$ sudo apt-get install git

Configure your install of git
https://help.github.com/articles/set-up-git/

Create SSH keys and add them to your github account 
https://help.github.com/articles/generating-ssh-keys/

Make sure your terminal window is currently working from your home directory

	$ cd ~

Using git, clone the latest version of IserveU to your machine

	$ git clone https://www.github.com/IserveU/IserveU

Install LAMP Server Stack (It will ask you to set a password for MySQL. Just use your regular password.)

	$ sudo apt-get install lamp-server^

Install Composer

	$ php -r "readfile('https://getcomposer.org/installer');" | php

	$ sudo mv composer.phar /usr/local/bin/

	$ alias composer='/usr/local/bin/composer.phar'

	$ composer

If you’ve successfully installed composer, your terminal will now be displaying a green list of commands

Install laravel 

	$ composer install global require "laravel/installer=~1.1"

Install IserveU (You will have to generate an OAuth token, just follow the instructions that come up in the terminal)

	$ composer install
	$ sudo chmod -R o+w storage/

Add laravel and composer to your PATH

	$ sudo gedit ~/.bashrc

Scroll to the bottom of the text editor that opens up and add these lines to it

	$ export PATH="$PATH:~/.composer/vendor/bin"
	$ alias composer='/usr/local/bin/composer.phar'

Save and exit, then type in your terminal

	$ source ~/.bashrc
	$ echo $PATH

If you’ve done that successfully, your terminal should display:

`/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/home/web/bin:~/.composer/vendor/bin`

Install node.js

	$ sudo apt-get install -y nodejs

Install npm

	$ sudo apt-get install -y npm

Install gulp

	$ sudo npm install --global gulp

Install bower

	$ sudo npm install --global bower
	$ sudo ln -s /usr/bin/nodejs /usr/bin/node

Install node-sass

	$ sudo npm install node-sass

Install gulp-sass

	$ sudo npm install gulp-sass

**You should now have all necessary installed software to begin deploying your local IserveU server**

**We’re now going to setup a virtualhost with LAMP**

Navigate to your root directory

	$ cd ~/../..

Create a file called iserveu.local.conf and begin editing it

	$ sudo gedit /etc/apache2/sites-available/iserveu.local.conf

Add this information to the file, then save and exit

`<VirtualHost *:80>`

`ServerAdmin admin@iserveu.local`

`ServerName iserveu.local`

`DocumentRoot /home/[your username]/IserveU/public`

`ErrorLog ${APACHE_LOG_DIR}/error.log`

`CustomLog ${APACHE_LOG_DIR}/access.log combined`

`</VirtualHost>`

Edit the main apache2 configuration file

	$ sudo gedit /etc/apache2/apache2.conf

Scroll near to the bottom where the other directories have been added, add this information to the file, then save and exit

`<Directory /home/[your username]/IserveU/public>`

`Options FollowSymLinks MultiViews`

`AllowOverride All`

`Order allow,deny`

`Require all granted`

`</Directory>`


Enable the iserveu.local virtual host

	$ sudo a2ensite iserveu.local.conf

Restart your apache server

	$ sudo service apache2 restart

Navigate to your IserveU root directory

	$ cd /home/[your username]/IserveU

Run these commands (It will take a while, as composer, bower and gulp need to download and install their dependencies)

	$ composer install
	$ sudo npm install
	$ bower install

**We're now going to set up your local IserveU database**

Install MySQL Workbench for Ubuntu on your Virtual Machine
	
http://dev.mysql.com/downloads/workbench/

Generate an API key for your database

	$ php artisan key:generate

Navigate to your IserveU directory and make a copy of .env.example that’s called .env (You made need to show hidden files by pressing Ctrl-H)

Open .env and set these variables:

`DB_HOST=localhost`

`DB_DATABASE=iserveu`

`DB_USERNAME=iserveu_user`

`DB_PASSWORD=[use your password here]`


Launch MySQL Workbench and create a new connection with username iserveu_user and the password that you set.

Under the management tab, click “Users and Privileges”, then click “Add Account”

Set the login name to iserveu_user, and password to the one you set. Under the “Administrative Roles” tab, give them access to every global privilege.

Click “Apply”

Connect to the local database under the “Database” dropdown menu.

Click “Create a new schema in the connected server” and name it iserveu

Migrate the database

	$ php artisan migrate
	$ php artisan db:seed

Run gulp

	$ gulp

Gulp should correctly compile all css and other dependencies, and you will see notifications from Laravel appear in the top right corner of the screen.

**If iserveu.local is now displaying a login screen in your web browser, you’ve done everything correctly. Remember to google error codes found in your error.log in /var/log/apache2 if anything goes wrong.**