### yum update zfs/kernel

One of the big problems with yum update is that zfs doesn't load after the update.  It's been difficult
to figure out exactly what's causing the problems, but it seems to be related to old kernels.  Before
an update, therefore, remove all kernels below the running kernel:

```
rpm -qa | grep ^kernel
uname -a
yum remove kernel-devel-2.6.32-431.20.3.el6.x86_64 kernel-2.6.32-431.20.3.el6.x86_64
```

After the reboot, be sure the zfs mounts are there:

```
df
```

If they are there, then

```
bivio release install_host_stream  # alias bihs
```

If they aren't there, then you can probably recover by updating the kernel again, because
the /var partition is on ext3 so the rpm/yum dbs are "out of date" with respect to the 
actual kernel.

Look at https://github.com/zfsonlinux/zfs/issues/1155 for another way to rebuild dkms/zfs.

There's also discussion here https://groups.google.com/a/zfsonlinux.org/forum/#!msg/zfs-discuss/IPYTeLMLuC4/mziz7T1i0wkJ about linking /usr/lib/dkms:

```
ln -s /usr/lib/dkms /usr/lib
```

If you see that the links in `/lib/modules/*/weak-updates/*` don't exist, then you'll need to

```
find /lib/modules -type l ! -readable 
# verify
find /lib/modules -type l ! -readable -exec rm {} \;
yum remove zfs zfs-dkms spl spl-dkms dkms
yum install zfs
```
