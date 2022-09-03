https://github.com/ddclient/ddclient

Oracle Linux 8

https://github.com/Whya5448/server-config/wiki/epel-8

```
dnf install ddclient
chown ddclient:ddclient /etc/ddclient.conf
chmod 600 /etc/ddclient.conf

mv /etc/ddclient.conf /var/cache/ddclient/
ln -s /etc/ddclient.conf /var/cache/ddclient/ddclient.conf

systemctl enable ddclient
systemctl start ddclient
```

SELinux 에 등록