```
title: Linux forget password of root
date: 2016-02-24
tags:
- linux
- ubuntu
- root
---
```
# Ubuntu
## Advanced options for Ubuntu
![Advanced options for Ubuntu](/images/Linux-forget-password-root/Linux-forget-password-root-1.png)
## recovery mode
press 'e' 
![recovery mode](/images/Linux-forget-password-root/Linux-forget-password-root-2.png)
## change `recovery nomodeset` to `single init=/bin/bash`
![recovery nomodeset](/images/Linux-forget-password-root/Linux-forget-password-root-4.png)
![single init=/bin/bash](/images/Linux-forget-password-root/Linux-forget-password-root-5.png)
## remount
1. `mount`
![mount](/images/Linux-forget-password-root/Linux-forget-password-root-6.png)
2. `mount -o remount, rw /`
3. `mount`
4. `passwd`
![remount](/images/Linux-forget-password-root/Linux-forget-password-root-7.png)

# Other reference
[鸟哥的Linux私房菜](http://vbird.dic.ksu.edu.tw/linux_basic/0160startlinux_6.php)
[centos](http://jingyan.baidu.com/article/7e440953f87f4a2fc0e2ef90.html)
