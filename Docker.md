### Install Docker

Visit [[http://download.fedoraproject.org/pub/epel/6/i386/repoview/epel-release.html]]
and get link for epel-release-*.rpm

```
rpm -U http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
yum -y install docker-io
chkconfig --add docker
service docker start
```

### Building bivio:centos6

```
docker pull centos:centos6
wget <repo>centos6-post.sh
perl -pi -e 's/^reboot//g' centos6-post.sh
cat > Dockerfile << 'EOF'
FROM centos:centos6
MAINTAINER Bivio Software <software@bivio.biz>
ADD . /cfg
RUN yum -y install wget screen
RUN sh /cfg/centos6-post.sh
EOF
docker build --tag=bivio:centos6 . > err 2>&1&
tail -f err
tar="bivio-centos6.docker"
docker save bivio:centos6 > $tar
scp $tar <repo>:/var/bdev
rm $tar
```

### Running bivio:centos6
```
scp <repo>:/var/bdev/bivio-centos6.docker
docker load < bivio-centos6.docker
rm bivio-centos6.docker
docker run -i -t -v /home/vagrant:/vagrant bivio:centos6 /bin/bash
curl https://raw.githubusercontent.com/biviosoftware/utilities/master/bin/fixup-docker.sh | sh
. /.bashrc
```

### Administering

List containers:

```
docker ps -a
```

Remove a container:

```
docker rm <name>
```

List images:

```
docker images -a
```

Remove an image:

```
docker rmi <image-id>
```

Attaching to a container with a new command, e.g. a non-interactive container running a server, can be attached
to by replacing the command with bash:

```
docker exec -it <container> bash
```

### Running as non-root

This should only be done inside a virtual machine, because Docker is not secure to run as a non-root
user (allows privilege escalation attacks). However, this is very convenient if you are running
with Vagrant.

Do this one time as root:

```bash
gpasswd -a $USER docker
sudo service docker restart
```

Then exit your login shell so you get the new group privileges when you login. You should see something like:

```bash
$ groups
vagrant docker
```

You can also put a password on the `docker` group:

```bash
# gpasswd docker
New Password:
```

Then as an order user:

``bash
$ newgrp docker
Password:
```
