### Setting up Jupyter

This is on CentOS 7 Atomic with our containers.

First build a new container locally:

```
docker run -it --name jupyter radiasoft/beamsim
su - vagrant

sha=SECRET

pip uninstall -y 'ipython[all]'
pip install jupyter
jupyter notebook --generate-config
cat > /home/vagrant/.jupyter/jupyter_notebook_config.py <<EOF
c.NotebookApp.port=8888
c.NotebookApp.open_browser=False
c.NotebookApp.ip='*'
c.NotebookApp.password=u'sha1:$sha'
EOF
mkdir jupyter
exit
exit
docker commit jupyter radiasoft/jupyter
docker rm -f jupyter
```

Then run the container (with Synergia):

```bash
docker run -u vagrant -d -p 8888:8888 -v /home/vagrant:/vagrant --name=jupyter radiasoft/jupyter /bin/bash -c '. ~/.bashrc; cd ~/jupyter; synergia --ipython notebook
```
