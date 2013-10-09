### Copy your SSH key to vagrant machine's root
(OSX only)
`pbcopy < ~/.ssh/id_rsa.pub`

```
$ vagrant ssh
$ sudo su
$ vim ~/.ssh/authorized_keys # (or nano, or whatever editor)
# Paste key
```