### Install Docker

Visit [[http://mirror.sfo12.us.leaseweb.net/epel/6/i386/repoview/epel-release.html]]
and get link for epel-release-*.rpm

```
rpm -U http://mirror.sfo12.us.leaseweb.net/epel/6/i386/epel-release-6-8.noarch.rpm
yum -y install docker-io
chkconfig --add docker
service docker start
```

### Building bivio:centos6

```
docker pull centos:centos6
wget <url>centos6-post.sh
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
docker save bivio:centos6 > "$(date +%Y%m%d%H%M%S)-bivio-centos6.tar"
```

