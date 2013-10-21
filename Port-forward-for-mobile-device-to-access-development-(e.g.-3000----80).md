```
### Forward 3000 to 80
sudo ipfw -f flush
sudo ipfw add 100 fwd 127.0.0.1,3000 tcp from any to any 80 in
```

Cannot do it in start up script since it requires sudo password