### Rails & Rack Environment
Definitely needed for staging and production
```
RACK_ENV=staging
RAILS_ENV=staging
```

### Gems related
```
SIDEKIQ_CONCURRENCY=3
SKIP_RAILS_ADMIN_INITIALIZER=false
```

### Secret Token (for generating cookie)
http://biggestfool.tumblr.com/post/24049554541/reminder-secret-token-rb-is-named-so-for-a-reason  
Use something like this:
```ruby
# app/config/initializers/secret_token.rb
if ENV['SECRET_TOKEN'].blank?
  raise 'SECRET_TOKEN environment variable must be set!'
end
YourApp::Application.config.secret_token = ENV['SECRET_TOKEN']
```
Then in `.env` file (Assumed you are using foreman)
```
SECRET_TOKEN="$(bundle exec rake secret)"
```

### Google Analytics
I guess almost every website use it?  
Lets just use a gem [`rack-google-analytics`](https://github.com/leehambley/rack-google-analytics/) to do it
```ruby
# config/application.rb
# Google Analytics
    if ENV["GOOGLE_ANALYTICS_CODE"]
      config.middleware.use Rack::GoogleAnalytics, tracker: ENV["GOOGLE_ANALYTICS_CODE"]
    end
```
```
# Comment it for development
GOOGLE_ANALYTICS_CODE=UA-00000000-1
```

### Amazon S3 & CloudFront
```
# S3 bucket information
S3_KEY=ADSADSADSADASDSADAD
S3_SECRET=DNasdhkNJA9892912r09u09q
S3_BUCKET=appname-development

# Serve assets via CloudFront
# ASSET_HOST="d109sajjdoi.cloudfront.net"
```

### Airbrake + [Errbit](https://github.com/errbit/errbit)
```
# Airbrake
# Staging and Production should have different API keys
AIRBRAKE_API_KEY=asdas98979dsiauh909idsaiu
```
