### Robot.txt

Our Robots.txt should be tested on [google webmaster tools](https://www.google.com/webmasters/tools/robots-analysis-ac?hl=en)

Just click **Health** and then **Blocked URLs**

Copy and paste in the following test cases.

```
### Should work

# Base
http://host.com


### Should not work

# Something dangerous
http://host.com/users/auth/facebook
```

And here is the starter template:
```erb
User-Agent: *

<%- if Rails.env.production? -%>

# Auth
Disallow: /sign_
Disallow: /users/auth
Disallow: /users/sign_

# Everything related to the user himself
Disallow: /my/*

# Sitemap
Sitemap: /sitemap.xml

<%- else -%>

# nothing should be indexed
Disallow: /

<%- end -%>
```