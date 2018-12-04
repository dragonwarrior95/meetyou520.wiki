# 一、阿里云系统上安装宝塔：
* yum install -y wget && wget -O install.sh http://download.bt.cn/install/install.sh && sh install.sh
# 二、阿里云上安装nginx：6步
* yum localinstall http://nginx.org/packages/centos/7/noarch/RPMS/nginx-release-centos-7-0.el7.ngx.noarch.rpm
* yum repolist enabled | grep "nginx*"
* yum -y install nginx  
* service nginx start
* systemctl enable nginx.service
* systemctl list-dependencies | grep nginx
# 三、安装mysql：
* yum -y localinstall  http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm
* yum repolist enabled | grep "mysql.*-community.*"
* service mysqld start
* systemctl enable mysqld.service
# 四、安装PHP：
* rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
* rpm -Uvh https://mirror.webtatic.com/yum/el7/webtatic-release.rpm
* yum repolist enabled | grep "webtatic*"
* yum -y install php72w php72w-fpm
* yum -y install php72w-mbstring php72w-common php72w-gd php72w-mcrypt
* yum -y install php72w-mysql php72w-xml php72w-cli php72w-devel
* yum -y install php72w-pecl-memcached php72w-pecl-redis php72w-opcache
* service php-fpm start

# 五、nginx卸载
* yum remove nginx

# 六、php卸载
* rpm -qa | grep php
* rpm -e [上面查出来的包名]
PS：参考链接[linux LNMP环境搭建](https://my.oschina.net/silents/blog/1616103)