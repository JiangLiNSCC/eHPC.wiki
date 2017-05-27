# 1. set hosts (For example)  改名
```

sudo vi /etc/hostname
sudo vi /etc/hosts
sudo reboot
# for slurm manager nodes : mnc1 ...
# for slurm compute nodes : ccn1 ...
# for slurm login nodes : lnc1 ...

```
# 2. SET global filesystem (example NFS. ) 

## * Set NFS storage 
```
sudo apt-get install nfs-kernel-server rpcbind
## on nfs server : 
sudo vi /etc/exports
####### in vi
/nfs/nfs1 mnc*(rw,sync,no_root_squash,no_subtree_check) ccn*(rw,sync,no_root_squash,no_subtree_check)
####### out vi

/etc/init.d/nfs-kernel-server restart  # only need For NFS server 
mount -t nfs -o nolock 10.133.100.67:/nfs/nfs1 /HOME  # need for all nodes (may need `mkdir /HOME` )
### set auto mount : add to /etc/fstab
10.133.100.67:/nfs/nfs1 /HOME nfs rw


```

# 3. Install SLURM 
[REF](http://www.linuxidc.com/Linux/2013-02/80029.htm)  

[REF SLURM DOC MYSQL](https://slurm.schedmd.com/accounting.html)
恢复故障的节点：
scontrol update nodename=ccn1 state=resume

# 4. Install GCC & MPI
```
sudo apt-get install build-essential gfortran libcr-dev
```

```
 wget http://www.mpich.org/static/downloads/3.2/mpich-3.2.tar.gz
tar xvf mpich-3.2.tar.gz
cd mpich-3.2
./configure CC=gcc CXX=gcc F77=gfortran FC=gfortran  --with-pm=hydra  --enable-g=all
make -j 12
make install
```
需要重新登录terminal 才能正常使用mpirun .


# Create users

useradd testuser1  -s /bin/bash
usermod -d /HOME/testuser1 -m testuser1

# Config ssh

免密码登录 
```
cd ~/.ssh
...

```
免host key 认证

# 4. Install ...
## Install gcc zlib openssl sqlite redis 

Ubuntu : 
```
sudo apt-get install build-essential
 sudo apt-get install zlib1g.dev
sudo apt-get install openssl
sudo apt-get install libssl-dev
sudo apt-get install libsqlite3-dev
sudo apt-get install redis-server
sudo apt-get install mysql-server mysql-client
sudo apt-get install git
```
RedHat : 

sudo yum install gcc

###
```
wget https://www.python.org/ftp/python/3.6.1/Python-3.6.1.tgz
tar xvf Python-3.6.1.tgz
cd Python-3.6.1
 mkdir -p ~/Python/3.6.1
./configure --prefix=$HOME/Python/3.6.1  --with-ensurepip   --with-threads --enable-shared --enable-unicode=ucs4
make && make install
export PATH=$HOME/Python/3.6.1/bin:$PATH
export LD_LIBRARY_PATH=$HOME/Python/3.6.1/lib:$LD_LIBRARY_PATH
pip3 install virtualenv
mkdir ~/venv_py3
virtualenv --system-site-packages $HOME/venv_py3
source ~/venv_py3/bin/activate
```
###

```
mkdir ~/git 
cd ~/git
git clone  https://github.com/JiangLiNSCC/eHPC.git
cd eHPC/newt-p3
cp  newt/sample_settings.py newt/settings.py
git checkout local
pip install -r ../requirements.txt

 python manage.py migrate
```

### create test user 

```
(venv_py3) testuser1@mnc1:~/git/eHPC/newt-p3$ python manage.py shell
 from django.contrib.auth.models import User
User.objects.create_user('testuser','test@test.com','******')
```

注意自己设置密码

###　run server 

(venv_py3) testuser1@mnc1:~/git/eHPC/newt-p3$ python manage.py runserver

### run worker 
(venv_py3) testuser1@mnc1:~/git/eHPC/newt-p3$ celery -A newt worker -Q local -l info --maxtasksperchild=1

### run test
```
testuser1@mnc1:~/git/eHPC/tests$ mkdir /tmp/newt_api
testuser1@mnc1:~/git/eHPC/tests$ mkdir ../../config
testuser1@mnc1:~/git/eHPC/tests$ cp test.conf.example ../../config/test.conf
testuser1@mnc1:~/git/eHPC/tests$ vi ../../config/test.conf  # 修改密码为自己设置的密码
testuser1@mnc1:~/git/eHPC/tests$ DEBUG=1 python -m unittest discover 
```
```


