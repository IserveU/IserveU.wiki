# Install Node Project Modules

Let's set up the Javascript dependencies on our local environment. Node and its packages are used to do small amounts of server side stuff and a lot of front end stuff. To get npm to fill the directory "node_modules" with all these script dependencies can be a pain. Although vagrant creates a virtual machine for us that runs windows, our shared folder with our source code sits on our host machine and kind of ruins everything.

## Mac/Linux Host

```
$ npm install
```

## On Windows Host

```
$ npm install --no-bin-links
```

The flag "--no-bin-links" is required if your node_modules file is ultimately in a NTFS file system outside of your virtual machine (Homestead is setup and running inside of a Windows environment)

## Problems With NPM Install

Due to Node sucking a lot of people find issues at this point, especially if your node install is hosted on a Windows machine. "Warnings" are common all the time but sometimes you will get an error like the following.

![](https://github.com/vergecommunications/verge/wiki/images/rename-not-permitted.png)

### Cache Clear

One thing that can help, especially after a few failed attempts or on an old install, is to clear the cache

```
$ npm cache clean
```

Additionally you can try to delete everything inside the node_modules directory as well as running the command.

### Run NPM Install Outside The VM

![](https://github.com/vergecommunications/verge/wiki/images/node-windows.png)

We've found that node's modules can be quite resource intensive and has a hard time installing modules. You can [install it](http://blog.teamtreehouse.com/install-node-js-npm-windows) and run npm install command outside of the virtual machine. Once you have done the NPM install you can return to working inside the virtual machine.

# Compile Front End Scripts

Now, simply run

```
npm run integrate-angular2
```
 And that should set you up nicely.

## Problems With Front End Scripts

This script runs a few commands in order:
```
npm install
jspm init --yes
npm run folder-fix
bower install
gulp
tsc
```

So if you encounter an error try running each in order until you find the one giving you an error

### Node SASS Error

You may run into a `node-sass` error on the gulp stage of the script. 

![](https://github.com/vergecommunications/verge/wiki/images/node-sass.png)

To fix this run the recommended command `npm rebuild node-sass --no-bin-links` and it should fix your problem. Otherwise you can update your package.json from the master branch and delete your node_modules, and re-run `npm run integrate-angular2`.

![](https://github.com/vergecommunications/verge/wiki/images/node-sass-fix.png)


### Gulp Hanging

If you happen to want be able to run gulp and your typescript compiler off of your local machine, just follow the same steps above. Running gulp and typescript on your local machine I find is a lot quicker than in your virtual machine. I recommend doing this if your running OSX or Linux and can easily run node packages from your bash/terminal (depending on what OS you are using). 
