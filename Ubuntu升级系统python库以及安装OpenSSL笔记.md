![python-2.7.11_openssl-0.15.1](https://cloud.githubusercontent.com/assets/12442896/13879235/598bc0fc-ed51-11e5-8dec-91caf9a75746.png)
* 首先下载 python 压缩包：
```shell
$ wget https://www.python.org/ftp/python/2.7.11/Python-2.7.11.tgz
$ tar -xf Python-2.7.11.tgz
```
* 到 Python-2.7.11 目录，修改 configure 文件让 python 安装到 `/usr/lib` 而不是默认的 `/usr/local/lib`，到时候两个版本的 python 会出很多不明的错误，例如pip安装的其他库文件。别跟我说什么 --prefix=/xx/xx，我怕设置错，改原文件最保险：
```shell
ac_default_prefix=/usr/local # 原内容
ac_default_prefix=/usr # 改后的内容
```
* 到 Python-2.7.11/Modules 目录，修改 Setup 文件，改两处地方，去掉代码前面的 #
```shell
# 第一处
zlib zlibmodule.c -I$(prefix)/include -L$(exec_prefix)/lib -lz
# 第二处
_ssl _ssl.c \
	-DUSE_SSL -I$(SSL)/include -I$(SSL)/include/openssl \
	-L$(SSL)/lib -lssl -lcrypto
```
* 改完后定位到 Python-2.7.11 开始 configure，记得加上 `--enable-unicode=ucs4`，否则安装 cryptography 的时候会报 `undefined symbol: PyUnicodeUCS4_AsASCIIString` 错误
```shell
$ cd Python-2.7.11
$ ./configure --enable-unicode=ucs4
```
* 上面的过程很漫长，可以另开一个终端开始安装依赖库，下面是 ubuntu 系统的命令，其他系统记得更换命令如 yum 以及依赖库名称
```shell
$ sudo apt-get install -y openssl
$ sudo apt-get install -y libssl-dev # 即 openssl-devel
$ sudo apt-get install -y libffi-dev # 即 libffi-devel
```
* 等 python 的 configure 结束后，运行下面两个命令：
```shell
$ make
$ sudo make install
```
* 等运行完 python 库也就安装完了，不信可以输入 `python` 看看版本。接下来安装 pip，即使已经安装过也要更新
```shell
$ sudo apt-get install -y python-pip
$ wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | sudo python
$ sudo easy_install --upgrade pip
```
* 不出意外 pip 会更新到8.1.1，最后安装 OpenSSL
```shell
$ sudo pip install pyOpenSSL
```
* 至此，大功告成啦！
* 如果运行 goagent-gtk.py 提示：请安装python-gtk2，那是因为新安装的 python 不搜索 dist-packages 目录，执行下面命令即可。
```shell
$ gedit ~/.bashrc
# 在弹出的文件中另起一行输入下面内容，然后保存文件并关闭
export PYTHONPATH=$PYTHONPATH:/usr/lib/python2.7/dist-packages:/usr/local/lib/python2.7/dist-packages
# 关闭文本编辑器后输入下面代码
$ source ~/.bashrc
```
* 如果 Ubuntu 系统托盘图标不显示：
```shell
$ sudo apt-get install -y python-appindicator
$ sudo apt-get install -y python-vte
```