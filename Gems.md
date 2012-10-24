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

### Ruby Core Related
```ruby
# The default URI library is faulty
gem 'addressable', require: "addressable/uri"
```

### Most app requires Auth
```ruby
# authetication
gem 'devise'

# authorization
gem 'cancan'
# Use roles for even easier management (optional, only if you want multi-roles)
gem 'easy_roles'
```

### Now worry about displaying stuff
```ruby
# JS & Templates & CSS
gem 'coffee-filter' # CoffeeScript inside HAML
gem 'haml-rails' # HAML instead of ERB
gem 'jquery-rails'
gem 'jquery-rails-cdn' # Use CDN for distributing jQuery file

gem 'bourbon' # Cross-browser style property mixin (SASS)
```

### Form
I don't see any better solution
```ruby
# forms
gem 'simple_form'
```

### Meta data
You know, like title, other meta tags inside head section  
I used to use helpers in my old projects  
But that is only because I didn't know it's existense
```ruby
# meta tags handling inside html head
gem 'meta-tags', require: 'meta_tags'
```

### Email Style
So you want to style email template using **separate CSS files**  
but render with **inline style**?
```ruby
# Email Style
gem 'roadie' # Inject CSS into email template as inline CSS
```

### Rails 3 only
You probably don't need this soon
Since it's in Rails 4
```ruby
# template caching from rails 4
gem 'cache_digests'
```

### Site Management
```ruby
# Very basic admin panel
gem 'rails_admin'
# There is another one which is more customizable: 
# gem 'activeadmin'
# But this will do for early stage
```

### Asset Group
```ruby
# Gems used only for assets and not required
# in production environments by default.
group :assets do
  gem 'sass-rails'
  gem 'coffee-rails'
  # Bootstrap SASS version
  gem 'bootstrap-sass'

  # Font Awesome, display icon with ease
  gem 'font-awesome-sass-rails'

  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  # gem 'therubyracer', platforms: :ruby

  # Oh the version is to prevent some gem requiring some old uglifier
  gem 'uglifier', '>= 1.0.3'
end
```

## Development & Test Group
```ruby
group :test, :development do
  # Testing
  gem 'rspec-rails'
  # Show failed test right after running a failed example
  # Allowing you to interrupt
  gem 'rspec-instafail'
  gem 'factory_girl_rails'
  gem 'capybara'
  gem 'poltergeist' # JS engine for capybara
  gem 'time_freeze', group: :test
  gem 'json_spec' # For handling JSON in spec

  # Stubbing some web request
  gem 'fakeweb'
  # DO NOT use webmock, it blocks ALL connections by default and search/worker won't work
  # gem 'webmock'

  # Generate fake data
  # More useful on development
  # I sometimes generate data by Factory Girl 
  # If I forgot to remove those data and generate something again
  # I got uniqueness validation error
  gem 'ffaker'

  ## Guard and Spork
  gem 'guard'
  gem 'guard-spork'
  gem 'guard-bundler'
  gem 'guard-rspec'
  gem 'guard-livereload'
  gem 'rack-livereload' # Support 'guard-livereload'
  gem 'spork', '~> 1.0rc' # Still in RC...
  # For listening file changes (OSX 10.8)
  gem 'rb-fsevent', require: false
  gem 'terminal-notifier-guard'

  ## Debugging
  # lets pry
  gem 'pry-rails'
  # catch emails
  gem 'mailcatcher'
  # Detect N+1 queries and unused eager loading
  gem 'bullet', group: :development
  # Load .env into ENV
  gem 'dotenv'

  # Tool for converting ERB files to HAML
  gem 'erb2haml', group: :development

end
```