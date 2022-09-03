https://github.com/ddclient/ddclient

Oracle Linux 8

https://github.com/Whya5448/server-config/wiki/epel-8

```
dnf install ddclient
chown ddclient:ddclient ddclient.conf
systemctl enable ddclient
systemctl start ddclient
```