# Vagrant Up

Each day to get your machine up and running you'll do something like this

![](https://github.com/iserveu/iserveu/wiki/images/daily.png)

# Backend Development

Once SSHed in navigate to your install and do the following to get your backend up to date

```
$ git pull
$ composer install
$ php artisan setup:defaults
```

This pulls down the latest verion, installs any of the latest packages required to make your install the same as everyone else and make sure you have the most recent settings and migrations applied.

# Front End Development

Even if you're a backend developer you will often need to see the way the UI is interacting with your API so make sure you run these any time you're working on component with a front end person.

```
$ git pull
$ yarn
$ bower install
$ php artisan setup:defaults
```

In your CLI, you can run `gulp watch`, which will watch your SASS, html, and Angular builds. Your files will be watched for any changes and be compiled into the `/public` directory.