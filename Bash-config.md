Read [this article](http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html)  
OSX terminal run .bash_profile on every new window

### Setup .bash_profile
```
if [ -f ~/.bashrc ]; then
   source ~/.bashrc
fi
if [ -f ~/.profile ]; then
   source ~/.profile
fi
```
### Setup .bashrc
Here is Pika's version:  
```
PATH=$PATH:$HOME/.rvm/bin # Add RVM to PATH for scripting

PATH=$PATH:/usr/local/rvm/bin # Add RVM to PATH for scripting

export EDITOR=vim
export BUNDLER_EDITOR=subl # Or Textmate

[[ -d "$HOME/bin" ]] && PATH=$PATH:$HOME/bin

# Put homebrew things before system things
[[ -d "/usr/local/bin" ]] && PATH=/usr/local/bin:$PATH

# bash completion (optional)
if [ -f `brew --prefix`/etc/bash_completion ]; then
    . `brew --prefix`/etc/bash_completion
fi
```
Note that the first 2 lines are added by RVM