Package management
------------
### Enforce apt to use IPv4
~~~bash
echo 'Acquire::ForceIPv4 "true";' | tee /etc/apt/apt.conf.d/99force-ipv4
~~~

### Add apt key
~~~bash
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv $KEYID
~~~