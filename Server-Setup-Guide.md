This guide tells you how to setup a machine so you are ready for IserveU.  Before you get started, you may want to learn a bit more about the tools we'll be using:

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


Install LAMP Server Stack (It will ask you to set a password for MySQL. Just use your regular password.)

	$ sudo apt-get install lamp-server^

Install Composer

	$ php -r "readfile('https://getcomposer.org/installer');" | php

	$ sudo mv composer.phar /usr/local/bin/

	$ alias composer='/usr/local/bin/composer.phar'

	$ composer

If you’ve successfully installed composer, your terminal will now be displaying a green list of commands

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