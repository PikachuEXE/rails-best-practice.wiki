Code for counting selectors (not rules) per sheet: https://coderwall.com/p/owhdga

Tried the [`css_spliter` gem](https://github.com/zweilove/css_splitter)  
But the performance really sucks

So I just split them manually (bootstrap vs other app styles)

You can read this article for increasing development performance as well:  
http://itreallymatters.net/post/45763483826/speeding-up-page-load-time-in-rails


### Stylesheet count limit
IE 8 (or even newer?) got 31 stylesheet limit
So in development just put `debug: false` at the end of stylesheet when debugging with IE