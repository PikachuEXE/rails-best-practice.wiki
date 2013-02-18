## OpenSSL Library problem
The one bundled with OSX is too old  
Need to use `homebrew` to install a new one:  
[Short Gist for that](https://gist.github.com/jfirebaugh/4007524)
**Deprecated! Please use the command below to install Ruby 2.0 instead.**

## Bundler
Problem:  
Cannot use bundler with HTTPS version of `rubygems.org` (gem source)
### 1. Use older version of bundler
This is also some SSL problem that might related to the problem above  
Just use `bundler-1.3.0.pre-7` by:  
`gem install bundler -v 1.3.0.pre.7`
### 2. Install Ruby 2.0 with extra things
- run `rvm requirements`
- Install everything listed for MRI
- `brew install curl-ca-bundle`
- Run the following to install ruby 2.0 (This links all the requirements and missing certificate)  
Notice this command still adds `--skip-openssl` to bypass some problem
```
rvm reinstall 2.0.0 --skip-openssl --with-opt-dir=$(brew --prefix openssl):$(brew --prefix sqlite):$(brew --prefix readline):$(brew --prefix autoconf):$(brew --prefix automake):$(brew --prefix apple-gcc42):$(brew --prefix libtool):$(brew --prefix pkg-config):$(brew --prefix libyaml):$(brew --prefix libxml2):$(brew --prefix libxslt):$(brew --prefix libksba):$(brew --prefix curl-ca-bundle)
```
- [The original comment for the above command](https://github.com/wayneeseguin/rvm/issues/1540#issuecomment-13660182)