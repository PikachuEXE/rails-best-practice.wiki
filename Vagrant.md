### Copy your SSH key to vagrant machine's root
(OSX only)
`pbcopy < ~/.ssh/id_rsa.pub`

```
$ vagrant ssh
$ sudo su
$ vim ~/.ssh/authorized_keys # (or nano, or whatever editor)
# Paste key
```

If you have added password before, you can remove by `passwd -l root`


## Some Gotcha
If you keep your vagrant machine up during sleep (or whatever the reason)  
The time system time in it becomes incorrect  
And when you are using anything related to Amazon S3 (like `asset_sync`)  
It will return `RequestTimeTooSkewed` error  

This is caused by incorrect system time with S3 server  
So you need to restart by using  
```
$ vagrant reload [optional machine name]
```
I assume you have `ntpd` installed, no?

Some related articles:
* http://www.bucketexplorer.com/documentation/amazon-s3--difference-between-requesttime-currenttime-too-large.html
