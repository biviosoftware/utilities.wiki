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

Little arrow in the lower left to get to Apps

![Little arrow in lower left to get to Apps](i/win-8.1-nic2-0.png)

PC Settings under P:

![PC Settings under P](i/win-8.1-nic2-1.png)

Control Panel in lower left:

![Control Panel in lower left](i/win-8.1-nic2-2.png)

View network status and tasks:

![View network status and tasks](i/win-8.1-nic2-3.png)

Ethernet 2 (double click):

![Ethernet 2 (double click)](i/win-8.1-nic2-4.png)

Properties (button):

![Properties (button))](i/win-8.1-nic2-5.png)

Internet Protocol Version 4 (TCP/IPv4) (double click description):

![Internet Protocol Version 4 (TCP/IPv4) (double click description)](i/win-8.1-nic2-6.png)

Use the following IP address (check):

```
IP address: 10.10.10
Subnet mask: 255.255.255.0
```

Also check "Use the following DNS server addresses.

![Use the following IP address](i/win-8.1-nic2-7.png)

Ta Da! You can connect to another vagrant box on 10.10.10.20 (z20.bivio.biz):

![Connected to z20.bivio.biz, PetShop App](i/win-8.1-nic2-8.png)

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

### Reassociating Vagrant with VirtualBox VM

Sometimes vagrant screws up and deletes the files in `.vagrant` in the vagrant instance directory. The VM
is still there in VirtualBox, you just have to reattach it.

First thing is to find your lost VM. This can be found by 

```
```

The `MachineEntry`s are ordered by creation. Make sure you pick the first one, because `vagrant up` (which 
probably destroyed your `.vagrant` directory) may have added a new entry. Here's an example entry:

```
<MachineEntry uuid="{47d5386a-2004-40f5-859c-13ff9945f012}" src="/Users/nagler/VirtualBox VMs/bdev_default_1413228406337_54539/bdev_default_1413228406337_54539.vbox"/>
```

The key bits are the `id` which is `47d5386a-2004-40f5-859c-13ff9945f012` and the first ten digits of the box 
name `1413228406`.

Then make sure you find the `index_uuid` which is located in `~/.vagrant.d/data/machine-index/index`.
This file is hash of hashes, which is indexed by a long number. The example entry (formatted nicely) 
in the bdev case looks like:

```
"2e88f6eed0f94ba49e9c95d0426f7895": {
  "local_data_path":"/Users/nagler/vagrant/bdev/.vagrant",
  "name":"default",
  "provider":"virtualbox",
  "state":"running",
  "vagrantfile_name":null,
  "vagrantfile_path":"/Users/nagler/vagrant/bdev",
  "updated_at":null,
  "extra_data": {
    "box": {
      "name":"bivio-centos6",
      "provider":"virtualbox",
      "version":"0"
    }
  }
}
```

The `index_uuid` that Vagrant creates is 2e88f6eed0f94ba49e9c95d0426f7895 in this example.

If your machine is still running, you'll need to update this file to change `state` to `running`. You can
tell if a machine is running by: 

```
VBoxManage list runningvms
```

This will also give you the same information so you can verify it 