### Reference
- https://gist.github.com/mhulse/4362104
- http://blog.blenderbox.com/2012/10/12/serving-font-face-fonts-to-firefox-from-an-s3-bucket
- http://docs.aws.amazon.com/AmazonS3/latest/dev/cors.html#how-do-i-enable-cors
- https://forums.aws.amazon.com/thread.jspa?threadID=114646&start=0&tstart=0 (workaround)


### Example
```xml
<CORSConfiguration>
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <MaxAgeSeconds>2592000</MaxAgeSeconds>
        <AllowedHeader>*</AllowedHeader>
        <ExposeHeader>Content-Length</ExposeHeader>
        <ExposeHeader>Date</ExposeHeader>
        <ExposeHeader>ETag</ExposeHeader>
        <ExposeHeader>Access-Control-Allow-Origin</ExposeHeader>
        <ExposeHeader>Connection</ExposeHeader>
    </CORSRule>
</CORSConfiguration>
```
Note: `2592000 seconds` = `30 days`
Also see [this doc](http://docs.aws.amazon.com/AmazonS3/latest/API/RESTBucketGETcors.html) to see what `MaxAgeSeconds` value should be set


### Workaround for CloudFront
- [How to only redirect some requests to other servers](http://stackoverflow.com/questions/19006305/firefox-does-not-render-fonts-from-cloudfront)
- [How to serve CORS from Rails](https://github.com/cyu/rack-cors)

**Some possible issues when using the gem**
- https://github.com/cyu/rack-cors/issues/32
- http://www.dougwaltman.com/blog/getting-cors-working-in-ruby-on-rails


Test with http://stackoverflow.com/questions/12173990/how-can-you-debug-a-cors-request-with-curl  
Example command for testing:
```
curl -I -H "Origin: http://localhost.com" http://localhost:3000/assets/fontawesome-webfont.woff
```


### Moving files across accounts (rare)
**The owner issue**
- http://bytesofpi.com/post/24646811238/making-files-public-in-amazon-s3-and-the-owner-problem
- http://stackoverflow.com/questions/9264062/how-can-i-make-a-s3-bucket-public-the-amazon-example-policy-doesnt-work