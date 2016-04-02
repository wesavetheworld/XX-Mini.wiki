## 解决Linux以及OS X系统启动报错：No module named OpenSSL

Ubuntu：
```shell
# 安装依赖库
$ sudo apt-get install -y libssl-dev # 即 openssl-devel
$ sudo apt-get install -y libffi-dev # 即 libffi-devel
# 安装并升级pip
$ sudo apt-get install -y python-pip
$ wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | sudo python
$ sudo easy_install --upgrade pip
# 安装pyOpenSSL
$ sudo pip install pyOpenSSL
```

Mac OS X：
```shell
$ brew install libffi
$ easy_install PyOpenSSL
$ easy_install PyCrypto
```

其他 Linux 系统：
```shell
$ yum install libffi-devel openssl-devel
$ pip install cryptography
```