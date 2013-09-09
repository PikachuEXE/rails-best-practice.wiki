## Rake
### General
* List tasks: `rake -T` (`-t` is different)

### DB
* Migrate: `rake db:migrate`
* Rollback `rake db:rollback (VERSION=YYYYMMDDhhmmss)` or `rake db:migrate:down STEP=N`
* Rollback & Migrate: (testing new migration)  
`rake db:migrate:redo`  
* Check status of migration (rollback before you delete a migration)  
`rake db:migrate:status`
* Prepare DB for test (will use schema.rb)  
`rake test:prepare`
* Common:
`rake db:migrate && rake db:migrate:redo test:prepare`

### Route
`rake routes`

## Non Rake
### Rails
* Creating new Rails App:  
`rails new APP_NAME --skip-bundle --database=postgresql --skip-test-unit`
1. You might want to import some gems at startup
2. PostgreSQL is the best
3. RSpec > Test Unit

### Bundler
* `bundle` == `bundle install`
* `bundle outdated` for listing outdated gems  
It's useful when you don't want to update too many things  
Which break things more easily without less trace

### Cells
Standard way to generate a cell with spec:  
`rails g cell some_cell some_action -e haml -t rspec`