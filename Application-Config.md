## `application.rb`
### Require statements
Only require the things you need
```
require "active_record/railtie"
require "action_controller/railtie"
require "action_mailer/railtie"
require "active_resource/railtie" # Not anymore in Rails 4
require "sprockets/railtie"
# require "rails/test_unit/railtie"
```

### Load `lib`
```ruby
# Custom directories with classes and modules you want to be autoloadable.
config.autoload_paths += %W(#{config.root}/lib)
```

### Load `concerns` (Already default in Rails 4)
```ruby
# Concerns (Already in Rails 4)
config.autoload_paths += %W(
  #{config.root}/app/controllers/concerns
  #{config.root}/app/models/concerns
)
```

### Prepend/Append mailer templates path
```ruby
# ActionMailer template root path
ActionMailer::Base.prepend_view_path(Rails.root.join("app/views/mailers"))
```

### Assets settings (move to `production.rb`?)
```ruby
    # was turned off to resolve issue with heroku precompile
    #   http://devcenter.heroku.com/articles/rails3x-asset-pipeline-cedar
    # now turned on as we use `heroku labs:enable user-env-compile`
    config.assets.initialize_on_precompile = true

    # assets;
    config.assets.precompile += [
      # rails admin needs these
      "rails_admin/rails_admin.js",
      "rails_admin/rails_admin.css",
      "rails_admin/jquery.colorpicker.js",
      "rails_admin/jquery.colorpicker.css",

      # ensure jquery is rendered on its own
      "jquery.js",
      "modernizr.js",
    ]

    # Version of your assets, change this if you want to expire all your assets
    config.assets.version = '1.0'

    # When using sprocket-rails, these must be set
    config.assets.js_compressor = :uglify
    config.assets.css_compressor = :sass
```

### Some default settings for generator
```ruby
# we don't want too much boilerplate
config.generators.template_engine :haml
config.generators.helper = false
config.generators.assets = false
config.generators.test_framework :rspec, view_specs: false
config.generators.fixture_replacement :factory_girl, dir: 'spec/factories'
```

## `development.rb`
### Class caching
```ruby
  # In the development environment your application's code is reloaded on
  # every request. This slows down response time but is perfect for development
  # since you don't have to restart the web server when you make code changes.
  config.cache_classes = false

  # Do not eager load code on boot.
  config.eager_load = false # Rails 4 only
```

### Asset debugging
```ruby
  # Do not compress assets
  config.assets.compress = false

  # Expands the lines which load the assets
  config.assets.debug = true
```

### Email debugging with mailcatcher
```ruby
  ### Email related
  ## Send email to mailcatcher
  config.action_mailer.delivery_method = :smtp
  config.action_mailer.smtp_settings = {
    address:        'localhost',
    port:           1025,
  }
  # change to true to allow email to be sent during development
  config.action_mailer.perform_deliveries = true
  config.action_mailer.raise_delivery_errors = true
  config.action_mailer.default charset: "utf-8"
  config.action_mailer.default_url_options = {
      host: 'localhost',
      port: 3000,
  }
```

## `test.rb`
### Class Caching
```ruby
  # The test environment is used exclusively to run your application's
  # test suite. You never need to work with it otherwise. Remember that
  # your test database is "scratch space" for the test suite and is wiped
  # and recreated between test runs. Don't rely on the data there!
  config.cache_classes = true

  # Do not eager load code on boot. This avoids loading your whole application
  # just for the purpose of running a single test. If you are using a tool that
  # preloads Rails for running tests, you may have to set it to true.
  config.eager_load = false
```

### Assets
```ruby
  # Configure static asset server for tests with Cache-Control for performance
  config.serve_static_assets = true
  config.static_cache_control = "public, max-age=3600"
```

### Something different
```ruby
  # Raise exceptions instead of rendering exception templates
  config.action_dispatch.show_exceptions = false

  # Disable request forgery protection in test environment
  config.action_controller.allow_forgery_protection    = false
```

### Email
```ruby
  # Tell Action Mailer not to deliver emails to the real world.
  # The :test delivery method accumulates sent emails in the
  # ActionMailer::Base.deliveries array.
  config.action_mailer.delivery_method = :test
  # set the url for links
  config.action_mailer.default_url_options = { host: 'test.host' }

  # Disable Roadie (mail CSS inject which is slow)
  config.roadie.enabled = false
```