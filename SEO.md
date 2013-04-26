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

### Sitemap
Template:
```builder
xml.instruct!
xml.urlset(
    'xmlns'.to_sym => "http://www.sitemaps.org/schemas/sitemap/0.9",
    'xmlns:image'.to_sym => "http://www.google.com/schemas/sitemap-image/1.1",
) do

  ### Public pages like homepage, FAQ, policy
  # Except homepage should be updated hourly to grab the figure, other pages should update daily
  xml.url do
    xml.loc root_url
    xml.changefreq("daily")
  end

  ### Resource pages
  ## index
  # xml.url do
  #   xml.loc resources_url
  #   xml.changefreq("daily") # or hourly
  # end

  ## for each resource item
  # Resource.find_each do |job|
  #   xml.url do
  #     xml.loc resource_url(resource)
  #     xml.changefreq("daily")
  #     xml.lastmod resource.updated_at.to_date.to_s(:db)
  #   end
  # end
end
```

### Route
```ruby
resource :sitemap, controller: "sitemap", only: :show
get "robots" => "sitemap#robots"
```