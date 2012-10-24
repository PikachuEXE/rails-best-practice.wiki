## Gemfile
### Source
Now the official Rubygems API is down (on 2012-Oct-24)
So you might want to use a temporary one
```ruby
# Temporary fix for bundler
# from http://hone.herokuapp.com/bundler%20heroku/2012/10/22/rubygems-and-the-dependency-api.html
# TODO: remove this once Rubygems is back
source "http://bundler-api.herokuapp.com"
# Temporary fix end

# Main source
#source "https://rubygems.org"

# Backup gem sources from
# http://stackoverflow.com/questions/8693319/where-can-i-install-gems-from-when-rubygems-org-is-down
#source "https://tokyo-m.rubygems.org"
#source "https://production.cf.rubygems.org"
```

### Specify Ruby version
You know we can specify ruby version with new version of bundler? (>= 1.2 I think)
```ruby
ruby '1.9.3'
```
Just add this line then it's done

### Rails
Cannot build an app without one (Hey this is Rails guide)
```ruby
gem 'rails', '3.2.8'

# Bundle edge Rails instead:
# gem 'rails', :git => 'git://github.com/rails/rails.git'
```

### DB
Heroku use PG, and it's really great actually  
Well of course for very small app you can always use `sq3lite`
```ruby
gem 'pg'
gem 'foreigner'
gem 'immigrant' # gem for adding missing foreign keys, run it once a while
```

### Web Server
The default one is crap :P
```ruby
# unicorn (Web server)
# Use `foreman start` to start
gem 'unicorn'
gem 'foreman'
```