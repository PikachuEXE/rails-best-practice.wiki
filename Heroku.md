### Asset Precompile
You can use
```ruby
config.assets.initialize_on_precompile = true
```
with
```
heroku labs:enable user-env-compile
```

### PG dump
http://stackoverflow.com/questions/7148663/how-to-import-a-big-database-from-heroku-to-local-mysql-or-sqlite3
https://devcenter.heroku.com/articles/heroku-postgres-import-export