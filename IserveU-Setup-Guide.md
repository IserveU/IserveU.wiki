Make sure you have [Setup Your Server](https://github.com/IserveU/IserveU/wiki/Server-Setup-Guide) so it is ready to host IserveU 

	$ git clone https://www.github.com/IserveU/IserveU

Install laravel 
Using git, clone the latest version of IserveU to your machine
Install IserveU (You will have to generate an OAuth token, just follow the instructions that come up in the terminal)

	$ composer install
	$ sudo chmod -R o+w storage/

Install bower

	$ sudo npm install --global bower 
	$ sudo ln -s /usr/bin/nodejs /usr/bin/node

Install node-sass

	$ sudo npm install node-sass (if running homestead on windows add --no-bin-links)

Install gulp-sass

	$ sudo npm install gulp-sass (if running homestead on windows add --no-bin-links)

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
	$ sudo npm install  (if running homestead on a windows machine add --no-bin-links)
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