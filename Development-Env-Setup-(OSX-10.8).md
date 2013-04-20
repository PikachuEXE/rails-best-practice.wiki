## XCode
* You actually just need the **XCode Command Line Tools**  
But the easiest way to download it is by installing **XCode**  
* There might be some links for **Command Line Tools** only  
Google it, or just try http://developer.apple.com/downloads

## RVM
Go [Official website](https://rvm.io/) for installation instruction  
There is also a GUI called [JewelryBox](http://unfiniti.com/software/mac/jewelrybox). Try it.

## Homebrew
### magic incantation for brew  
check here to make sure it hasn't changed… https://github.com/mxcl/homebrew/wiki/installation
`ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"`

### run brew doctor as suggested

* `brew doctor`

* Most likely you will have to fix brew paths  
But since you can do it with custom bash config
You should read that page now and come back

* Run `brew doctor` again to ensure it's done!

* Make folder for LaunchAgent (Just do it)  
`mkdir /usr/local/Cellar`

### Optional, but why not
`brew install bash-completion`

### Or just use Zsh

## OSX 10.8
### 1. Install XQuartz
* This will be needed for a few packages, as X11 is no longer included in OSX.
* http://xquartz.macosforge.org/landing/
* Install the latest version (currently http://xquartz.macosforge.org/downloads/SL/XQuartz-2.7.4.dmg)
* You can try to ignore this and see what fails

### 2. Install GCC
* `brew tap homebrew/dupes`
* `brew install apple-gcc42`
* If you have GCC missing problem  
`ln -sf /usr/bin/gcc-4.2 /usr/bin/gcc`

## Use Homebrew to install things
* `brew update` (update formula)  
* `brew install git`
* `brew install mongodb`
* `brew install redis`
* `brew install sqlite`
* `brew install postgresql` *Additional config required (see below)

## PG setup
* follow info to start postgres and init the db  
`initdb /usr/local/var/postgres -E 'UTF-8'`  

* If folder already exists just  
`sudo rm -rf /usr/local/var/postgres`  

* then make sure PostgreSQL load on startup  
1. `mkdir -p ~/Library/LaunchAgents`  
2. `ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents`  
3. `launchctl load -w ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist`

**Now go set the `client_min_messages` to warning, to avoid log spam. But actually I don't care**

* `vim /usr/local/var/postgres/postgresql.conf`
* `client_min_messages = warning           # values in order of decreasing detail:`

## Git Setup

### Global config
You can do these by CUI or GUI
* `git config --global user.name "pikachuexe"`  
* `git config --global user.email "pikachuexe@gmail.com"`  
You can only do this through CUI (with git from homebrew)  
* `git config --global credential.helper osxkeychain` (This is for https)

### GitHub
**Follow [these steps](https://help.github.com/articles/generating-ssh-keys) to add SSH key, and add to GitHub**

### GUI
**I recommend [SourceTree](http://www.sourcetreeapp.com/) for Git GUI**  
**You just need to register (Free) to use it forever**

### Get the database running…

* `cp database.yml.example database.yml`
* added `host: localhost` to database.yml 
* `rake db:create`
* `rake db:migrate`