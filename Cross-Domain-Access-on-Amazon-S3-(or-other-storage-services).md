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