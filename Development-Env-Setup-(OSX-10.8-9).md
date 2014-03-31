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

### Commandline Auto-Completion
`brew install bash-completion`  
or  
Install [Oh my zsh](https://github.com/robbyrussell/oh-my-zsh)  
And use [[Zsh Bash config]]

## OSX 10.8
### 1. Install XQuartz
* This will be needed for a few packages, as X11 is no longer included in OSX.
* http://xquartz.macosforge.org/landing/
* Install the latest version (currently http://xquartz.macosforge.org/downloads/SL/XQuartz-2.7.5.dmg)
* You can try to ignore this and see what fails

### 2. Install GCC
* `brew tap homebrew/dupes`
* `brew install apple-gcc42`
* If you have GCC missing problem  
`ln -sf /usr/bin/gcc-4.2 /usr/bin/gcc`

## Use Homebrew to install things
* `brew update` (update formula)  
* `brew install git`
* `brew install redis`
* `brew install memcached`
* `brew install sqlite`
* `brew install postgresql` *Additional config required (see below)

Might have something missing in the above list, so I put everything here: (2014-03-31)
```
advancecomp		fontforge		git			imagemagick		libevent		libtool			mysql			pcre			snowcrash
apple-gcc42		freetype		glib			intltool		libffi			libwmf			openexr			pixman			sqlite
atk			gd			go			jasper			libgpg-error		libxml2			openssl			pkg-config		ttfautohint
autoconf		gdbm			gobject-introspection	jbig2dec		libksba			libxslt			openssl-osx-ca		pngcrush		webp
automake		gdk-pixbuf		gtk+			jhead			liblqr			libyaml			openssl098		postgresql		wget
cairo			gettext			harfbuzz		jpeg			libpng			little-cms		optipng			readline		xz
curl-ca-bundle		ghostscript		icu4c			jpegoptim		librsvg			little-cms2		ossp-uuid		redis			zsh
fontconfig		gifsicle		ilmbase			libcroco		libtiff			memcached		pango			scons
```

## PG setup
I write these based on `brew info postgresql`  
Try those written in `brew info postgresql` first  

### Might be outdated, try those written in `brew info postgresql` first!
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
These are examples, don't brainlessly **copy & paste**  
* `git config --global user.name "pikachuexe"`  
* `git config --global user.email "pikachuexe@gmail.com"`  
You can only do this through CUI (with git from homebrew)  
* `git config --global credential.helper osxkeychain` (This is for https)

### GitHub
**Follow [these steps](https://help.github.com/articles/generating-ssh-keys) to add SSH key, and add to GitHub**

### GUI
**I recommend [SourceTree](http://www.sourcetreeapp.com/) for Git GUI**  
**You just need to register (Free) to use it forever**  

### Get the app running…

* `cd <path-to-project>`
* `cp .env.example .env` ([`dotenv`](https://github.com/PikachuEXE/rails-best-practice/wiki/Development-Env-Setup-%28OSX-10.8%29))
* `cp config/database.yml.example config/database.yml`
* `rake db:create`
* `rake db:migrate`
* `rake test:prepare`

## More Dev tools
[Gas Mask](http://www.clockwise.ee/gasmask/) for changing hosts on OSX easily
[Lingon](http://lingon.en.softonic.com/mac) for managing launching agents
[atMonitor](http://www.atpurpose.com/atMonitor/) for monitoring local processes
