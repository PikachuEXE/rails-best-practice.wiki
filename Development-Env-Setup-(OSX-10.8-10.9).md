## XCode
* You actually just need the **XCode Command Line Tools**  
But the easiest way to download it is by installing **XCode**  
* There might be some links for **Command Line Tools** only  
Google it, or just try http://developer.apple.com/downloads

### Console Setup
`brew install bash-completion`  
or  
Install [Oh my zsh](https://github.com/robbyrussell/oh-my-zsh)  
And use [[Zsh Bash config]]

## Homebrew
### magic incantation for brew  
check here to make sure it hasn't changed… https://github.com/mxcl/homebrew/wiki/installation

### run brew doctor as suggested

* `brew doctor`

* Most likely you will have to fix brew paths  
But since you can do it with custom bash config
You should read that page now and come back

* Run `brew doctor` again to ensure it's done!

## Use Homebrew to install things
* `brew tap homebrew/versions` (from `https://github.com/Homebrew/homebrew-versions`)
  Useful for some missing packages like `gcc48`, `gcc49`
* `brew update` (update formula)  
* `brew install imagemagick`
* `brew install git`
* `brew install redis`
* `brew install memcached`
* `brew install mongodb`
* `brew install sqlite`
* `brew install postgresql93` *Additional config required (see below)

## RVM
Go [Official website](https://rvm.io/) for installation instruction  
Note: You will need some packages before installing MRI, which better be install through homebrew, such as:
- gcc48

## PG setup
Check `brew info postgresql93`  

### Set the default encoding to UTF-8
http://stackoverflow.com/questions/16736891/pgerror-error-new-encoding-utf8-is-incompatible

### If you don't have `Role does not exist` error
http://stackoverflow.com/questions/8639424/role-does-not-exist-and-unable-to-create-database-when-using-postgresql

**(Optional) Now you can set the `client_min_messages` to warning, to avoid log spam.**

* `vim /usr/local/var/postgres/postgresql.conf`
* `client_min_messages = warning           # values in order of decreasing detail:`

## Git Setup

### Global config
You can do these by CUI or GUI  
These are examples, don't brainlessly **copy & paste**  
* `$ git config --global user.name "username"`  
* `$ git config --global user.email "username@email.com"`  
You can only do this through CUI (with git from homebrew)  
* `$ git config --global credential.helper osxkeychain` (This is for https)

### GitHub
**Follow [these steps](https://help.github.com/articles/generating-ssh-keys) to add SSH key, and add to GitHub**

### GUI
**I recommend [SourceTree](http://www.sourcetreeapp.com/) for Git GUI**  
**You just need to register (Free) to use it forever**  

### Get the app running…

* `cd <path-to-project>`
* `cp .env.example .env`
* `cp config/database.yml.example config/database.yml`
* `rake db:create`
* `rake db:migrate && rake test:prepare`
* `rake db:seed` if necessary

## More Dev tools
- [Gas Mask](http://www.clockwise.ee/gasmask/) for changing hosts on OSX easily
- [Lingon](http://lingon.en.softonic.com/mac) for managing launching agents
- [atMonitor](http://www.atpurpose.com/atMonitor/) for monitoring local processes
- I should have a blog post for this...