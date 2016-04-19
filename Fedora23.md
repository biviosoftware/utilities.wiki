### Setting up Fedora 23

#### Install

You need to setup the following:

* Network: Set IPv4 manually. Use 8.8.8.8 and 8.8.4.4 for DNS. Set hostname.
* Time: Turn on network time
* Software: Minimal install
* Disk: Maybe need to reclaim space if machine was installed already. Use default install.
* Root: set password. Do not create any users.

After the install, you'll need to destroy the `/home` logical volume:

```bash
unmount /home
vi /etc/fstab
# Remove /home line
lvremove /dev/mapper/*-home
```

We don't use local space for /home.

#### Salt

You'll need to know `MASTER` and `MINION` host names.

New system (MINION)

```bash
MASTER=XXX.bivio.biz
umask 027
dnf -y install salt-minion
# For some reason this is setup with open perms. Unnecessary
chmod -R o-rwx /etc/salt
mkdir /etc/salt/minion.d
echo "master: $MASTER" > /etc/salt/minion.d/master.conf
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
