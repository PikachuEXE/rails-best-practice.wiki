### Secret Token (for generating cookie)
http://biggestfool.tumblr.com/post/24049554541/reminder-secret-token-rb-is-named-so-for-a-reason
Use something like this:
```ruby
# app/config/initializers/secret_token.rb
YourApp::Application.config.secret_token = ENV['APP_SECRET_TOKEN']
```
Then in `.env` file (Assumed you are using foreman)
```
APP_SECRET_TOKEN='(Any random string, the longer the better)'
```
