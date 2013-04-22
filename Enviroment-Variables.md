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
SECRET_TOKEN='(Any random string, the longer the better, try to use bundle exec rake secret)'
```
