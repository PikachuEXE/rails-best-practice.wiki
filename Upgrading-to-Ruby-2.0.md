## OpenSSL Library problem
The one bundled with OSX is too old  
Need to use `homebrew` to install a new one:  
[Short Gist for that](https://gist.github.com/jfirebaugh/4007524)  
Update: RVM should take care of it now, try the default install command

## Download Certificate
https://gist.github.com/mislav/5026283

## Bundler
Problem:  
Cannot use bundler with HTTPS version of `rubygems.org` (gem source)

Two methods to choose:  
Which one is better? Not sure
### 1. Use older version of bundler
This is also some SSL problem that might related to the problem above  
Just use `bundler-1.3.0.pre-7` by:  
`gem install bundler -v 1.3.0.pre.7`
### 2. Or just change the source to HTTP version
`source 'http://rubygems.org'`