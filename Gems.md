## No more `bundle exec`
[A Tip from coderwall](https://coderwall.com/p/a_8-bw) (Give it a like or heart or something)  
[`rubygems-bundler`](https://github.com/mpapis/rubygems-bundler)

## `Gemfile`
### Source
No backup -,-
```ruby
# Main source
source "https://rubygems.org"
```

### Specify Ruby version
You know we can specify ruby version with new version of bundler? (>= 1.2 I think)
```ruby
ruby '1.9.3'
```
Just add this line then it's done

### Ruby Core Related
```ruby
# The default URI library is faulty
gem 'addressable', require: "addressable/uri"
```

### Rails
Cannot build an app without one (Hey this is Rails guide)
```ruby
gem 'rails', '3.2.9'

# Bundle edge Rails instead:
# gem 'rails', :git => 'git://github.com/rails/rails.git'
```

### DB
Heroku use PG, and it's really great actually  
Well of course for very small app you can always use `sq3lite`
```ruby
gem 'pg'
gem 'foreigner'
```

### Web Server
The default one is crap :P
```ruby
# unicorn (Web server)
# Use `foreman start` to start
gem 'unicorn'
gem 'foreman'
```

### Heroku stuff
```ruby
# Exceptions and Performance (Heroku)
gem "airbrake"
gem "newrelic_rpm"
# Caching
gem "memcachier" # should be loaded first
gem "dalli"
```

### Ruby way of caching? No thanks
```ruby
# Caching Module extracted from Rails
gem "memoist"
```

### Background job might be needed
```ruby
# Background Processing
gem 'sidekiq'
gem 'redis'
```

### Uploads
```ruby
# Uploads
gem 'carrierwave'
gem 'fog', '>=1.3.1'
gem 'rmagick'
```

### Google Analytics
Why embed your own JS when someone does it already?  
```ruby
# Enable Google analytics without custom JS
gem 'rack-google-analytics'
```

### Most app requires Auth
```ruby
# authetication
gem 'devise'

# authorization
gem 'cancan'
# Use roles for even easier management (optional, only if you want multi-roles)
# gem 'easy_roles'
# or
# gem 'rolify'
```

### Now worry about Assets & Templates
```ruby
# Assets & Templates
# You might not need it, but it enables your app to be cached (by google for example) and still got JS & CSS displayed
# Also you can setup CloudFront afterwards
gem 'asset_sync'

gem 'coffee-filter'    # CoffeeScript inside HAML
gem 'haml-rails'       # HAML instead of ERB
gem 'jquery-rails'
gem 'jquery-rails-cdn' # Use CDN for distributing jQuery file
gem 'bourbon'          # Cross-browser style property mixin
```

### Cells
```ruby
# Cells, Micro VC
gem "cells"
gem "actionmailer-with-request" # Required for using cells in action mailer
```

### Use Ruby to write SQL query
```ruby
# ActiveRecord.query in Ruby
gem "squeel"
```

### Form
I don't see any better solution
```ruby
# forms
gem 'simple_form'
# extension
gem 'simple_form_fancy_uploads' # There might be better extensions, explore regularly
```

### Paagination
```ruby
# Pagination
gem 'kaminari'
```

### Meta data
You know, like title, other meta tags inside head section  
I used to use helpers in my old projects  
But that is only because I didn't know it's existense
```ruby
# meta tags handling inside html head
gem 'meta-tags', require: 'meta_tags'
```

### Searching
Free:
```ruby
# Search
gem "scoped_search"
```
Got money? `Solr` or `ElasticSearch`

### Email Style
So you want to style email template using **separate CSS files**  
but render with **inline style**?
```ruby
# Email Style
gem 'roadie' # Inject CSS into email template as inline CSS
```

### I18n
```ruby
# Internationalisation (I18n) for JS
gem 'i18n-js', '>= 3.0.0.rc3'
```

### API
You can try Grape as well  
Or build your convention using RABL
```ruby
# Build API
gem "rocket_pants"
```

### A/B Testing
Let user give their opinion without notice
```ruby
# A/B Testing
gem "split", require: 'split/dashboard'
gem 'split-analytics', require: 'split/analytics'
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
  gem "rspec-rails"
  gem "rspec-cells"
  gem 'fuubar' # Great RSpec format
  gem "factory_girl_rails"
  gem "capybara" # Web Interaction
  gem "poltergeist" # JS engine for capybara
  gem "time_freeze" # Freeze! Drop down your weapons!
  gem "json_spec" # For handling JSON in spec

  # Stubbing some web request
  gem "fakeweb"
  # DO NOT use webmock, it blocks ALL connections by default and search/worker won't work
  # gem "webmock"

  # Generate fake data
  # More useful on development maybe
  # Since generated data needs to be deleted manually and people often forget to do that
  gem 'ffaker'

  ## Guard and spork
  gem 'guard'
  gem 'guard-spork'
  gem 'guard-bundler'
  gem 'guard-rspec'
  gem 'guard-livereload'
  gem 'rack-livereload'
  gem 'spork', '~> 1.0rc'
  # For listening file changes
  gem 'rb-fsevent', require: false
  gem 'terminal-notifier-guard'

  ## Debugging
  # lets pry
  gem "pry-rails"
  # catch emails
  gem "mailcatcher"  # so we can use : Then show me the page

  # Load .env into ENV
  gem 'dotenv'
end

# Tools
group :development do
  # find missing foreign keys
  gem "immigrant"

  # convert ERB to HAML
  gem "erb2haml"

  # Detect N+1 queries and unused eager loading
  gem "bullet"

  # Gives you some footnotes for params, sessions, routes, stuff
  gem "rails-footnotes", '>= 3.7.5.rc4'
end
```
