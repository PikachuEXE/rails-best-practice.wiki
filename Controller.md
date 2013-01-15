## Exception Handling
### Static Page
Not too bad as final fallback, but you might want more something more (with an extra notification?)

### Dynamic
You can use [`rescue_form`](http://api.rubyonrails.org/classes/ActiveSupport/Rescuable/ClassMethods.html) to rescue common exceptions like `ActiveRecord::RecordNotFound` or `CanCan::AccessDenied`  
Got other exceptions? Handle them type by type or just leave them back to a static page (but might make the handling page style inconsistent)


## Caching
### fresh_when (for caching)
http://apidock.com/rails/ActionController/ConditionalGet/fresh_when  
Notice there are other methods, look at the right sidebar

A great article written by Heroku talking about that module's methods:  
https://devcenter.heroku.com/articles/http-caching-ruby-rails