### Fixing VirtualBox Guest Additions

You might get the error message you can't load "guest additions".  vboxvfs isn't loading so you need to
reload the guest additions on the VM.  Here's what you do:

* vboxwebsrv --version
* Find your version in http://download.virtualbox.org/virtualbox/
* Get the link to VBoxGuestAdditions_*.iso
* vagrant ssh
* sudo su -
* wget http://download.virtualbox.org/virtualbox/4.3.18/VBoxGuestAdditions_4.3.18.iso
* mount -t iso9660 -o loop VBoxGuestAdditions_4.3.18.iso /mnt
* cd /mnt
* sh VBoxLinuxAdditions.run
* exit
* exit
* vagrant reload

### Installing Docker

* Visit http://mirror.sfo12.us.leaseweb.net/epel/6/i386/repoview/epel-release.html
* Install key: rpm -U http://mirror.sfo12.us.leaseweb.net/epel/6/i386/epel-release-6-8.noarch.rpm
* yum -y install docker-io
* chkconfig --add docker
* service docker start
* docker pull centos:centos6
* Do wget from centos6-post.sh
* perl -pi -e 's/^reboot//g' centos6-post.sh
* Create Dockerfile
```
cat > Dockerfile << 'EOF'
FROM centos:centos6
MAINTAINER Bivio Software <software@bivio.biz>
ADD . /cfg
RUN yum -y install wget screen
RUN sh /cfg/centos6-post.sh
EOF
```
* docker build --tag=bivio:centos6 . > err 2>&1&
* tail -f err


