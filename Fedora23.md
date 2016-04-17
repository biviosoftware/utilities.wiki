### Setting up Fedora 23

#### Install

You need to install the minimal system

#### Salt

You'll need to know `MASTER` and `MINION` host names.

New system (MINION)

```bash
MASTER=base-host-name
umask 027
dnf -y install salt-minion
# For some reason this is setup with open perms. Unnecessary
chmod -R o-rwx /etc/salt
echo "master: $MASTER.bivio.biz" > /etc/salt/minion.d/master.conf
systemctl enable salt-minion
systemctl start salt-minion
```

Master:

```bash
service salt-master exec_bash
salt-key -A
salt MINION state.apply
```

If you need to debug, on the minion:

```bash
salt-call -l debug state.apply
```

You may need to update iptables with the new minion's IP.
