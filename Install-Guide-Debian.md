## First boot setup
Some cleanup and install the basics:

```
apt-get install aptitude
aptitude update; aptitude full-upgrade;
aptitude purge nfs-common libnfsidmap2
aptitude purge mutt exim4 exim4-base
aptitude install mc htop 
aptitude install apt-transport-https irqbalance
```

xfce

```
aptitude install xfce4
aptitude install xfce4-terminal
```

## Virtualbox

If problem after installing virtualbox: 
https://bugs.launchpad.net/ubuntu/+source/virtualbox/+bug/1571210
