```
## Install gcc zlib openssl 

Ubuntu : 

sudo apt-get install build-essential
 sudo apt-get install zlib1g.dev
sudo apt-get install openssl
sudo apt-get install libssl-dev

RedHat : 

sudo yum install gcc

###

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

###

mdkir ~/git 
cd ~/git
git clone
 
```