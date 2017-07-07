Package management
------------
### Enforce apt to use IPv4
~~~bash
echo 'Acquire::ForceIPv4 "true";' | tee /etc/apt/apt.conf.d/99force-ipv4
~~~