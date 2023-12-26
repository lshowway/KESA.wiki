Welcome to the KESA wiki!
> We recommend python's virtual environment, I think it is lighter than Anaconda, and it is easy to create different virtual environments for different projects. I think it is more suitable for researchers.
## 0. install openssl (if the openssl version is two low, pip install shows SSL/TSL error)
### 0.1 download
> `wget https://www.openssl.org/source/openssl-3.1.0-alpha1.tar.gz`
### 0.2 config
> `./config --prefix=/home/LAB/zhaoqh/.openssl-3.1.0 --openssldir=/home/LAB/zhaoqh/.openssl-3.1.0`
### 0.3 compile
> `make`
> `make test` (should be All tests successful.)
### 0.4 install
> `make install`
### 0.5 config path
> `export PATH=/home/LAB/zhaoqh/.openssl-3.1.0/bin:$PATH`


## 1. install python (take python 3.6.5 for example)
### 1.1 download
> `wget https://www.python.org/ftp/python/3.6.5/Python-3.6.5.tgz`    
> (Update!) we recommend 3.7.5 `wget https://www.python.org/ftp/python/3.7.5/Python-3.7.5.tgz`, because with 3.6.5 version, when num_words is set to more than 0 on dataload torch, it will report `signal number 32 out of range` error.  
> `tar xvf Python-3.6.5.tgz`  
> `cd Python-3.6.5`
### 1.2 config
> `./configure --enable-optimizations --with-ensurepip=install  --enable-loadable-sqlite-extensions  --prefix=$HOME/.python3.6.5 --with-openssl=$HOME/.openssl-3.1.0`  
> `--enable-loadable-sqlite-extensions`: used for enable sqlite3, otherwise, no module named _sqlite3 will report  
> `--prefix $HOME/.python3.6.5`: install python to this path, it is necessary for non-root user
### 1.3 compile & modify openssl path
> `make -j 8`  
> `-j`: distributed process
### 1.4 install
> `make install`  
> vi Python3.10.8/Module/Setup  
> and uncomment 4 lines:  
> OPENSSL=/home/LAB/zhaoqh/.openssl-3.1.0  
> _ssl _ssl.c \  
>    -I$(OPENSSL)/include -L$(OPENSSL)/lib64 \  
>    -lssl -lcrypto
### 1.5 config python path
> `vi ~/.bashrc`  
> add `export PATH=$HOME/.python3.6.5/bin:$PATH` (path is same to the above)  
> `source ~/.bashrc`

## 2. create python virtual environment
### 2.1 create
> after python 3.6.5 is installed  
> `python3 -m venv myvirtualenvname`
### 2.2 activate
> `source myvirtualenvname/bin/activate`
### 2.3 deactivate
> just `deactivate`
## 3. install packages you need just in this project
> `pip install -r requirements.txt`
