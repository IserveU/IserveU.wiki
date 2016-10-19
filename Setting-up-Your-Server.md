These instructions cover how to setup your local environment so it is able to handle a verge install and workflow.

## Get A Terminal and Git

Luckily for mac/linux users they have a nice terminal built into their operating system, windows users do not though. For windows users installing git from [The Git Website | https://git-scm.com/downloads] then [follow the instructions](https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/) will give you both the git software and a nice terminal to use when you install the full package.

Mac and linux users can just (Follow these instructions)[https://git-scm.com/book/en/v2/Getting-Started-Installing-Git]

## SSH Keys

You have to use SSH keys if you're going to program professionally, typing in passwords 100 times a day is not sustainable or seccure. SSH keys are also required to connect to the remote server and github, so there isn't really any way to get around them.

(Generate an SSH key pair)[https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/] and place them in your home directory in a folder called .ssh (This is the convention)


## Git Clone

Use your SSH key add it to your [git hub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) then navigate to the directory that you want to put your copy of the in, and run

```
git clone git@github.com:vergecommunications/verge.git

```

If it asks you for your github password when you run this command your ssh keys still aren't working, and you need to get that sorted out. There are [helpful resources](https://help.github.com/articles/generating-an-ssh-key/)helpful resources here.

![](https://github.com/vergecommunications/verge/wiki/images/documentroot.png)

It is a good idea to try keeping your installs close to your root directory to avoid issues with NPM creating deep directory structures on Windows machines in the examples below we're installing verge at /www/verge. 

## Homestead Setup

Follow the [official documentation](http://laravel.com/docs/5.2/homestead) to get Homestead running on your local computer. 

![](https://github.com/vergecommunications/verge/wiki/images/homestead-clone.png)

The homestead install will use a file called homestead.yaml to provision the machine, here is an example YAML file used for getting Verge running when verge was installed on a windows computer. Note the use of the SSH keys, we are copying them to the Vagrant machine so that when you are inside it you can still use them to connect to other computers.

```
ip: "192.168.69.2"
memory: 2048
cpus: 2
provider: virtualbox

authorize: ~/.ssh/id_rsa.pub

keys:
    - ~/.ssh/id_rsa

folders:
    - map: /www
      to: /home/vagrant/Code

sites:
    - map: verge.local
      to: /home/vagrant/Code/verge/public
      schedule: true

databases:
    - verge
```

![](https://github.com/vergecommunications/verge/wiki/images/vagrant-box-add.png)

Provision your machine with the code ('vagrant up') and ssh into your machine with (`vagrant ssh`) to get started. Don't forget to follow the whole set of insturctions carefully, remember to add the url to your hosts file.

![](https://github.com/vergecommunications/verge/wiki/images/hosts.png)


# Check URL

If you go to home `http://verge.local` you should now find a blank page or some rendering error which tells you you're on the right track. 

It should not look like the screen below:

![](https://github.com/vergecommunications/verge/wiki/images/name_not_resolved.png)