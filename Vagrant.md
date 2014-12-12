### Dump vm info

```
vboxmanage showvminfo 'my_vm'
```

### VirtualBox setup private network

List the interfaces:

```
vboxmanage list hostonlyifs
```

```
Create the host-only interface:
$ vboxmanage hostonlyif create
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Interface 'vboxnet5' was successfully created
```

Set the IP address (netmask defaults to /24):

```
vboxmanage hostonlyif ipconfig vboxnet5 --ip 10.10.10.1
```

Setup the network adapter (nic2, because nic1 has to be NAT):

```
vboxmanage modifyvm my_vm --hostonlyadapter2 vboxnet5
vboxmanage modifyvm my_vm --nic2 hostonly
```

Then you have to modify your network config to be static. We have DNS 
hostnames `z1.bivio.biz` (host), `z2.bivio.biz` (first guest), etc. This allows you 
to setup SSL with `*.bivio.biz` cert.

I'd recommend using a block, say, `z10`, `z11`, and `z12` to setup a cluster associated with one application
that way you can have different blocks (up to z50 right now) for the different hosts. You can also use these
IPs for Docker, which is why they are `zN` and not `vN`.

#### Windows 8.1 Configuring Host Adapter

Go to the Start page, then click the little arrow in the lower left:

![Click down arrow to get to App List](i/win-8.1-nic2-0.png)

Click on PC Settings:

![Click PC Settings](i/win-8.1-nic2-1.png)

### Fixing VirtualBox Guest Additions

You might get the error message you can't load "guest additions".  vboxvfs isn't loading so you need to
reload the guest additions on the VM.  Here's what you do:

On your mac:

```
vboxwebsrv --version
```

Find your version in http://download.virtualbox.org/virtualbox/.
Get the link to VBoxGuestAdditions_*.iso

```
vagrant ssh
sudo su -
# Make sure your development kernel is up to date
yum update kernel-devel
wget http://download.virtualbox.org/virtualbox/4.3.18/VBoxGuestAdditions_4.3.18.iso
mount -t iso9660 -o loop VBoxGuestAdditions_4.3.18.iso /mnt
cd /mnt
sh VBoxLinuxAdditions.run
exit
exit
vagrant reload
```


