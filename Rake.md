### General
* List tasks: `rake -T` (`-t` is different)

### DB
* Migrate: `rake db:migrate`
* Rollback `rake db:rollback`
* Rollback & Migrate: (testing new migration)  
`rake db:migrate:redo`  
* Check status of migration (rollback before you delete a migration)  
`rake db:migrate:status`
* Prepare DB for test (will use schema.rb)  
`rake test:prepare`

### Route
`rake routes`