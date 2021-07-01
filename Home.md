``Welcome to the now-zero wiki!

（竟然有wiki，看来我是弱机）

1、虚拟机+linux安装

readme里面讲了，如果虚拟机增强功能安装失败了，可以百度一下就搞定了。

此时此刻，建议大家做个系统快照。（以后一些重要的节点都可以做个快照啊，以后出什么问题就可以恢复一下）

**
##记录一下新的想法

开始的思路是vmbox + ubuntu + ros,但是ros等有很多版本啊，在一起会不会有问题啊。

所以思路应该变成vmbox + ubuntu + docker/k8s + ros..., 就是将应用都安装在容器里面。^_^**
***

（学东东好难，本来搞ROS的，结果得先学习docker，工欲善其事，必先利其器）

2、学习一下docker/k8s

2.1 学习docker

分享两个网址：

入门到精通：https://yeasy.gitbook.io/docker_practice/

如何安装（上面的网址也讲了如何安装，但是这个更清楚）：https://phoenixnap.com/kb/install-docker-on-ubuntu-20-04

所以根据第二个网址，选择了安装ubuntu20.04 默认的。

再就是看到docker-io、docker-ce、docker-engine，是不同机构维护命名不同而已，不要纠结，docker版本能匹配就好。

2.2 docker入门啦
> 安装：

> _sudo apt-get remove docker docker-engine docker.io_

> _sudo apt install docker.io_
搞定。。。。

启动和配置
_sudo systemctl start docker_

_sudo systemctl enable docker_

_sudo groupadd docker_

_sudo usermod -aG docker [user]  （making sure to replace [user] with your username)_

2.3 概念

-镜像
-容器
-仓库

算了自己看书吧，容器基础的就不写了，我就自己研究了。https://yeasy.gitbook.io/docker_practice/
如果发现更好的书，再补充。




