# Install Node Project Modules

Let's set up the Javascript dependencies on our local environment. Node and its packages are used to do small amounts of server side stuff and a lot of front end stuff. To get npm to fill the directory "node_modules" with all these script dependencies can be a pain.

## Mac/Linux Host

On mac/linux we use a tool called yarn which is a smarter package manager.

```
$ sudo npm install yarn -g
$ yarn
```

## On Windows Host

```
$ npm install --no-bin-links
```

The flag "--no-bin-links" is required if your node_modules file is ultimately in a NTFS file system outside of your virtual machine (Homestead is setup and running inside of a Windows environment)

## Problems With NPM Install

Due to Node sucking a lot of people find issues at this point, especially if your node install is hosted on a Windows machine. "Warnings" are common all the time but sometimes you will get an error like the following.

![](https://github.com/iserveu/iserveu/wiki/images/rename-not-permitted.png)

### Cache Clear

One thing that can help, especially after a few failed attempts or on an old install, is to clear the cache

```
$ npm cache clean
```

Additionally you can try to delete everything inside the node_modules directory as well as running the command.

### Run NPM Install Outside The VM

![](https://github.com/iserveu/iserveu/wiki/images/node-windows.png)

We've found that node's modules can be quite resource intensive and has a hard time installing modules. You can [install it](http://blog.teamtreehouse.com/install-node-js-npm-windows) and run npm install command outside of the virtual machine. Once you have done the NPM install you can return to working inside the virtual machine.

# Compile Front End Scripts

Now, simply run

```
$ npm run dev
```
