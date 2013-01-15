## Gem `rubygems-bundler`
### How
Simple. Just:
```
gem install rubygems-bundler
gem regenerate_binstubs # only once
```

You can [read original article here](https://coderwall.com/p/a_8-bw)



## Old gemset (I no longer use)
### Why
Well since bundler is out you can just use `bundle exec rake` to just load your things  
But if you want to skip a few keystrokes and still want loading faster

### Advantages
* Less keystrokes
* Load faster (`bundle exec` require a little more time on startup)

### Drawbacks
* Takes more space
* You need to update gems in different gemsets separately

### How
file: `.rvmrc`  
content:
```
rvm use --create ruby-1.9.3@gemset_name
```
You can ignore it or check it in  
Depends on whether you want to force the team to use gemset or not  