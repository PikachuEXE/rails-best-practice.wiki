Read [this article](http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html)  
OSX terminal run .bash_profile on every new window

### Setup `.profile`
This is common for all shells like `bash` and `zsh`
```

export PATH="$PATH:$HOME/.rvm/bin" # Add RVM to PATH for scripting
export PGHOST=localhost

### User specific bin
[[ -d "~/bin" ]] && export PATH="$PATH:~/bin"

export EDITOR=subl
export BUNDLER_EDITOR=subl

### RVM
## Single User
[[ -f "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"
## Multi User
[[ -f "/usr/local/rvm/scripts/rvm" ]] && source "/usr/local/rvm/scripts/rvm"

### Custom bin?
[[ -d "$HOME/bin" ]] && export PATH="$PATH:$HOME/bin"

### Project Specific Binstubs
export PATH="./bin:$PATH"

### Homebrew
# Put homebrew things before system things
[[ -d "/usr/local/bin" ]] && export PATH=/usr/local/bin:$PATH

### Heroku
[[ -d "/usr/local/heroku/bin" ]] && export PATH=$PATH:/usr/local/heroku/bin

### SSL
export SSL_CERT_FILE=/usr/local/etc/openssl/cert.pem

### RVM
## Single User
[[ -f "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"
## Multi User
[[ -f "/usr/local/rvm/scripts/rvm" ]] && source "/usr/local/rvm/scripts/rvm"
```

### Setup `.zshrc`
I love [zsh](https://github.com/robbyrussell/oh-my-zsh)!!
```
# Path to your oh-my-zsh configuration.
ZSH=$HOME/.oh-my-zsh

# Set name of the theme to load.
# Look in ~/.oh-my-zsh/themes/
# Optionally, if you set this to "random", it'll load a random theme each
# time that oh-my-zsh is loaded.
ZSH_THEME="tjkirch"

# Example aliases
# alias zshconfig="mate ~/.zshrc"
# alias ohmyzsh="mate ~/.oh-my-zsh"

# Set to this to use case-sensitive completion
# CASE_SENSITIVE="true"

# Comment this out to disable bi-weekly auto-update checks
# DISABLE_AUTO_UPDATE="true"

# Uncomment to change how many often would you like to wait before auto-updates occur? (in days)
# export UPDATE_ZSH_DAYS=13

# Uncomment following line if you want to disable colors in ls
# DISABLE_LS_COLORS="true"

# Uncomment following line if you want to disable autosetting terminal title.
DISABLE_AUTO_TITLE="true"

# Uncomment following line if you want red dots to be displayed while waiting for completion
# COMPLETION_WAITING_DOTS="true"

# Which plugins would you like to load? (plugins can be found in ~/.oh-my-zsh/plugins/*)
# Custom plugins may be added to ~/.oh-my-zsh/custom/plugins/
# Example format: plugins=(rails git textmate ruby lighthouse)
plugins=(osx rails git ruby brew bundler heroku)

source $ZSH/oh-my-zsh.sh

# Customize to your needs...

### Profile
[[ -f ~/.profile ]] && source ~/.profile
```

### Setup `.bash_profile`
Call both `.bashrc` & common shell profile
```
[[ -f ~/.bashrc ]] && source ~/.bashrc
[[ -f ~/.profile ]] && source ~/.profile
```
### Setup `.bashrc`
This file should only contain bash only things, like adding bash addons  
Here is Pika's version:  
```
[[ -f `brew --prefix`/etc/bash_completion ]] && source `brew --prefix`/etc/bash_completion
```