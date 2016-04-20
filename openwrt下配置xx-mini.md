*1 申请APPID，若用公用可跳过此步。https://github.com/XX-net/XX-Net/wiki/how-to-create-my-appids    写的很详细。   

*2 下载xx-mini并解压缩，根据主页说明修改proxy.ini。   

*3 使用winscp上传xx-mini文件夹到任意路由路径。   

*4 使用putty ssh指令安装xx-mini支持库，具体如下：      
  1> 安装python     
   # opkg install python      
  2> 安装openssl     
   # opkg install pyopenssl python-openssl --force-depends --force-overwrite     
                       --force-depends --force-overwrite指令应该是强制安装的意思，如果能直接安装不用加，如果安装错误可以尝试，但是可能会出现其他错误，我强制安装没有问题，不保证其他朋友不出问题。       

*5 使用SSH 指令运行xx-mini                  
  # python /../xx-mini/propy.PY
    路径根据自己吧文件放的位置调整。    
      
*如果开始扫描IP了应该就属于安装成功了，慢慢的等扫描结束吧。            

*有其他小问题可以去            
https://github.com/xyuanmu/XX-Mini/issues/55         
https://github.com/xyuanmu/XX-Mini/issues/12         
*看一下，总的来说不管任何系统，就是第一步安装支持库，第二部运行程序。        
*等扫描结束后正常运行后可添加启动项，然后就万事大吉了。
         
最后再次感谢xyuanmu的无私奉献，还有热心帮助~