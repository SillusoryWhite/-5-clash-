#如何在最新的树莓派5上安装可用的clash
## 使用情况介绍
硬件：树莓派5
烧录系统 ：
Debian version：13 (trixie)
Release date：1 Oct 2025
Python 3.11.2
### 1. 下载clash verge
首先需要了解清楚自己树莓派的操作系统位数。在树莓派命令行中输入
```Bash
uname -m
```
一般都为arm64位（aarch64）
从
https://github.com/clash-verge-rev/clash-verge-rev/releases
上下载Clash.Verge_x.x.x_arm64.deb的安装包，注意是arm64，不是amd64
### 2. 安装deb
右键点击安装即可，中途可能要输入几次账号密码

------------


### 3.配置clash verge
#### 1.环境配置：
回到主目录，通过对bashrc中文件进行修改来配置clash环境
```
cd
sudo nano .bashrc
```
在打开的bashrc文件最下方添加环境配置指令
```
export http_proxy="http://127.0.0.1:7897"
export https_proxy="http://127.0.0.1:7897"
export all_proxy="socks5://127.0.0.1:7897"
```
添加后按ctrl+x退出，再按y保存
使环境指令生效
```
source .bashrc
```
重启树莓派，使配置生效。
```
sudo reboot
```
注意：这一步一定要做，否则会无法正常使用代理
#### 2.导入配置文件
从开始菜单可以打开clash，然后在订阅里导入订阅的网址即可导入配置文件，然后使用系统代理即可正常使用代理
