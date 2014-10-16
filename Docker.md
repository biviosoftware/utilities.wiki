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
# wget <url>centos6-post.sh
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
tar="bivio-centos6-HEAD-$(date +%Y%m%d_%H%M%S).tar"
docker save bivio:centos6 > $tar
# Upload to source repository and link to HEAD
rm $tar
```

### Running bivio:centos6
```
bivio release download_file bivio-centos6-HEAD.tar
docker load < bivio-centos6-HEAD.tar
rm bivio-centos6-HEAD.tar
docker run -t -i bivio:centos6 /bin/bash
```