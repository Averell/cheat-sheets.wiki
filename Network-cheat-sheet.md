Firewall
------------
### Forward ip ports from one IP address to another IP address in the same network
```
#!/bin/sh
# See also: https://serverfault.com/questions/586486/how-to-do-the-port-forwarding-from-one-ip-to-another-ip-in-same-network


echo 1 > /proc/sys/net/ipv4/ip_forward

#iptables -F
#iptables -t nat -F
#iptables -X

iptables -t nat -A PREROUTING -p tcp --dport $TCP_PORT -j DNAT --to-destination $DEST_IP:$TCP_PORT
iptables -t nat -A POSTROUTING -p tcp -d $DEST_IP --dport $TCP_PORT -j SNAT --to-source $SOURCE_IP
```