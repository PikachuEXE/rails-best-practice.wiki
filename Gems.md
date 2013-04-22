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
ruby '2.0.0'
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
gem 'rails', '3.2.12'
# Rails 4 Backport
gem 'strong_parameters', github: 'rails/strong_parameters'

# Bundle edge Rails instead:
# gem 'rails', :git => 'git://github.com/rails/rails.git'
```

### DB
Heroku use PG, and it's really great actually  
Well of course for very small app you can always use `sq3lite`
```ruby
# PostgreSQL for sure
gem 'pg'
# Support for managing foreign key constraints
gem 'foreigner'
# Find missing foreign keys constraints
gem 'immigrant', group: :development
```

### Web Server
The default one is crap :P
```ruby
# unicorn (Web server)
# Use `foreman start` to start
gem 'unicorn'
gem 'foreman'
```

### Caching
```ruby
# Sets the memcached environment variables
# Should be loaded before `dalli`
gem 'memcachier'
# New cache store, default for Rails 4
gem 'dalli'
# New partial template caching method for Rails 4
gem 'cache_digests'
# Caching items in a collection
# Also works with `cache_digests`
gem 'multi_fetch_fragments'
# Memorize the returned value of methods
# Good for method with expensive calculation
gem 'memoist'
```

### App config
```ruby
gem 'settingslogic'
```

### ActiveRecord extensions
```ruby
# ActiveRecord.query in Ruby
gem 'squeel'
# Case insensitive `where` for ActiveRecord
gem 'where_lower'
# Getting Record with friendly ID
gem 'friendly_id'
```

### Authentication, Authorization, Roles, etc
```ruby
gem 'devise'
gem 'cancan'
gem 'easy_roles'
gem 'omniauth-facebook'
gem 'omniauth-linkedin'
```

### API wrappers
```ruby
# Facebook API wrapper
gem 'koala'
gem 'xmpp4r_facebook' # send Facebook chat message
# LinkedIn API wrapper
gem 'linkedin'
```

### Background job might be needed
```ruby
gem 'sidekiq'
```

### Uploads
```ruby
# Uploads
gem 'carrierwave'
gem 'fog', '>=1.3.1'
gem 'mini_magick'
```

### Template
```ruby
gem 'haml-rails'
# Create links from text
gem 'rails_autolink'

## Cells, Micro VC
gem 'cells'
gem 'rspec-cells', group: :test
# Required for using cells in action mailer
# Commented since it jams mail preview and we are not using cells in mailer yet
#gem 'actionmailer-with-request'
```

### Forms
```ruby
gem 'simple_form'
```

### Pagination
```ruby
gem 'kaminari'
```

### Metadata
```ruby
gem 'meta-tags', require: 'meta_tags'
```

### JS & CSS
```ruby
gem 'asset_sync'
gem 'jquery-rails'
gem 'jquery-ui-rails'
# Use CDN for delivering jQuery file
gem 'jquery-rails-cdn'
```

### JS Internationalisation
```ruby
gem 'i18n-js', '>= 3.0.0.rc3'
```

### Email
```ruby
# Inject CSS into email template as inline CSS
gem 'roadie'
```

### Administration
```ruby
gem 'rails_admin'
```

### Build API
```ruby
gem 'rocket_pants'
```

### Searching
```ruby
gem 'scoped_search'
```

### Scheduled Tasks
```ruby
gem 'clockwork'
```

## JS plugins as gems
```ruby
# Modernizr
gem 'modernizr'
# Show time in JS
gem 'rails-timeago'
# underscore
gem 'underscore-rails'
# RubyJS
gem 'rubyjs-rails'
# Noty, a jQuery Notification Plugin
gem 'noty-rails'
```

### A/B Testing
Let user give their opinion without notice
```ruby
gem "split", require: 'split/dashboard'
```

### Enable Google analytics without custom JS
```ruby
gem 'rack-google-analytics'
```

### Exceptions and Performance
```ruby
gem 'airbrake'
gem 'newrelic_rpm'
```

### Asset Group
```ruby
# Gems used only for assets and not required
# in production environments by default.
group :assets do
  gem 'sprockets', '2.2.2.backport1'
  gem 'sass-rails'
  gem 'coffee-rails'
  # Bootstrap SASS version
  gem 'bootstrap-sass'
  # Font Awesome, display icon with ease
  gem 'font-awesome-sass-rails'

  # Compass for Rails
  gem 'compass-rails'

  # Cross-browser style property mixin
  gem 'bourbon'

  # See https://github.com/sstephenson/execjs#readme for more supported runtimes
  # gem 'therubyracer', platforms: :ruby

  gem 'uglifier'
end
```

## Development & Test Group
```ruby
group :test, :development do
  # Testing
  gem 'rspec-rails'
  gem 'fuubar', group: :test
  gem 'capybara', group: :test
  gem 'poltergeist', group: :test # JS engine for capybara
  gem 'time_freeze', group: :test
  gem 'json_spec', group: :test # For handling JSON in spec
  gem 'shoulda-matchers', group: :test # More Rails matchers
  gem 'rspec-given', group: :test # Given/When/Then

  # Stubbing some web request
  gem "fakeweb"
  # DO NOT use webmock, it blocks ALL connections by default and search/worker won't work
  # gem "webmock"

  # Generate fake data
  gem 'ffaker'
  gem 'factory_girl_rails'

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

  # Load .env into ENV
  gem 'dotenv-rails'
end

# Tools
group :development do
  # convert ERB to HAML
  gem 'erb2haml'

  # Detect N+1 queries and unused eager loading
  gem 'bullet'

  # Gives you some footnotes for params, sessions, routes, stuff
  gem 'rails-footnotes'

  # catch emails
  # Since it has dependency with bundled gems and has no integration with the app
  # Please just use `gem install`
  # gem "mailcatcher"

  # Disable annoying asset served messages
  gem 'quiet_assets'

  # Much better error page
  gem 'better_errors'
  gem 'binding_of_caller'

  # See Routes without `rake routes`
  gem 'sextant'

  # For Rails Panel
  # https://github.com/dejan/rails_panel
  gem 'meta_request'
end

# Since this is also loaded on production, cannot put it inside dev and test group
# Render emails like a webpage
gem "mail_view"
```
