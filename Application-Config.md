## `application.rb`
### Require statements
Only require the things you need
```
require "active_record/railtie"
require "action_controller/railtie"
require "action_mailer/railtie"
require "active_resource/railtie"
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

### Some default settings for generator
```ruby
# we don't want too much boilerplate
config.generators.template_engine :haml
config.generators.helper = false
config.generators.assets = false
config.generators.test_framework :rspec, view_specs: false
config.generators.fixture_replacement :factory_girl, dir: 'spec/factories'
```

