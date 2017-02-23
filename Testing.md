# Why?

Testing is important when you're working with this many people on a project because it saves them the time of thinking that they are at fault for a bug that is actually yours. Pushing up code with accidental bugs is going to happen, but pushing up code that you know has bugs is a shitty thing to do.

#Dummy Data

For basic testing you can add dummy data during testing. At least one of each status of motion are added as well as a users for the 4 different user roles:

- user@iserveu.ca
- citizen@iserveu.ca
- admin@iserveu.ca
- representative@iserveu.ca

Each with the password abcd1234

# Back End Specific

## Migrations

If you changed any of the migration files you need to run the refresh code to make sure that changes can be rolled back.

```
php artisan migrate:refresh
```

Also take a copy of the live database and run 
```
php artisan setup:defaults
php artisan migrate:refresh
```

This may turn up some other bugs (that weren't your fault) but after you have fiddled around with the migrations you can raise a github issue easily.

## Running Tests

Run the tests from your iserveu directory using

```
phpunit //All tests
phpunit --filter the_name_of_a_test //Just one test (Maybe one that is causing problems)
phpunit test/Module/Section //Only runs the tests inside this folder
```

## Structure

Each module or section of the app that has a "Top Level" link has a directory in the base of testing structured like this

**Integration**

* \<*Module*\>StandardFeaturesTest.php (Integration of any standard features traits to be run)

* \<*Module*\>AnIntegrationTest.php (Testing to integrate anything that has been discovered as a fault or is unique to this module)

**Interface**

* \<*Module*\>ApiTest.php (Any JSON Api Testing)

* \<*Module*\>RenderingTest.php  (Any blade template testing)

**Permission**

* \<*Module*\>Permissions.php (Base toolkit to extend)

* *\<Status\>\<Module\>*Test.php (Tests for the module when in any status)

**Model**

* *\<Module\>*RelationsTest.php

* *\<Module\>*GettersTest.php 

* *\<Module\>*SettersTest.php 

* *\<Module\>*EventsTest.php (Testing cascading deletes, events etc)

# Help

You can't merge in because of tests failing and it can be annoying when you haven't done anything wrong but the tests wont pass. Most of the time this means that your application is actually broken, even if the things you are working on are OK. Especially if you create a pull request and Travis is working, or if you have checked out the master branch and it's still failing.

## Usually Works

```
composer install
npm install --no-bin-links
php artisan migrate:refresh
php artisan setup:initialize 
```

## Works 99% of the Time

Delete "settings.json" from iserveu/storage

Delete initialize folder from iserveu/storage/app

Drop all tables from your database

Check that your .env file is using QUEUE_DRIVER=sync

Run steps in "Usually Works"

------
#Front End Specific

## Protractor Setup
* copy `protractor.config.js.example` to `protractor.config.js`
* open `protractor.config.js` and change the `baseUrl` value to your local testing url
* install protractor globally on your vagrant `$ npm install -g protractor`
* install the [latest version of node](https://nodejs.org/en/download/current/) it needs to be 7+

## Install Java

On Linux
* `sudo apt-get install openjdk-9-jre-headless` (9 Requires Ubuntu 16.04 +)

On Mac
[Java SDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## Update Webdriver
This pulls in dependencies for protractor that you may not have (selenium) so you don't have to install selenium by itself
* `sudo webdriver-manager update`

## Installing Chrome on your vagrant
* add the ppa key `$ wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add - `
* install the repo `$ sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'`
* update your package list `$ sudo apt-get update`
* install google-chrome `$ sudo apt-get install google-chrome-stable`

## Running The tests
* `protractor protractor.conf.js`

# Setting Up X Virtual FrameBuffer (A Virtual GUI)

If you want to setup protractor to run on a machine with no window (For CI Testing or if you are running the site off 
* `$ sudo apt-get install xvfb`
* start it in background `$ Xvfb :10 -screen 0 1920x1080x24 -ac &`
* set the display for your session `export DISPLAY=:10`

## Common Errors
### Error Code `105`
fix: `$ npm install`

### Error Code `135`
fix: `$ sudo webdriver-manager update`

#Protractor tests Style Guide
[read this.](http://www.protractortest.org/#/style-guide)