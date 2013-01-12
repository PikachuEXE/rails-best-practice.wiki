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