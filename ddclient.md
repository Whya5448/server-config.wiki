https://github.com/ddclient/ddclient

## Oracle Linux 8

https://github.com/Whya5448/server-config/wiki/epel-8

```
sudo dnf install ddclient
sudo systemctl enable ddclient
sudo systemctl start ddclient
```

/etc/ddclient.conf

## Ubuntu 22

(GUI)
```
sudo apt install ddclient
```

## Config ##

```
use=web, web=locallhost.com

##
## CloudFlare (www.cloudflare.com)
##
protocol=cloudflare,           \
zone=domain.tld,               \
ttl=1,                         \
login=token,                   \
password=input-your-token-here \
domain.tld

```