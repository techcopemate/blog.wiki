# 步骤流水
## root账号
服务器创建ssh链接

修改
.ssh/authorized_keys


Host zaoyi
  HostName 180.76.163.142
  User root
  PreferredAuthentications publickey
  IdentityFile ~/.ssh/id_mbp_rsa


## nginx

For Ubuntu replace codename with Ubuntu distribution codename, and append the following to the end of the /etc/apt/sources.list file:
deb http://nginx.org/packages/ubuntu/ codename nginx
deb-src http://nginx.org/packages/ubuntu/ codename nginx
deb http://nginx.org/packages/ubuntu/ trusty nginx
deb-src http://nginx.org/packages/ubuntu/ trusty nginx

For Debian/Ubuntu then run the following commands:
apt-get update
apt-get install nginx

codename：
Ubuntu:
Version
Codename
Supported Platforms
12.04
precise
x86_64, i386
14.04
trusty
x86_64, i386, aarch64/arm64
16.04
xenial
x86_64, i386, ppc64el


## php-fpm／php安装
php-fpm在php5.3之后，合并到php了。所以只需要安装php
通过源码安装http://www.th7.cn/system/lin/201410/74518.shtml
然后cp sapi/fpm/init.d.php-fpm /etc/init.d/php-fpm

自启动添加到了/etc/rc.local

下载wget下载后。
http://php.net/manual/zh/install.unix.nginx.php
注意在ngix配置中，添加root

完成后的是：
http://180.76.163.142/index.php

## gitlab+ci
https://mirror.tuna.tsinghua.edu.cn/help/gitlab-ce/
gitlab: Thank you for installing GitLab!
gitlab: To configure and start GitLab, RUN THE FOLLOWING COMMAND:

sudo gitlab-ctl reconfigure

gitlab: GitLab should be reachable at http://instance-ykerpel9
gitlab: Otherwise configure GitLab for your system by editing /etc/gitlab/gitlab.rb file
gitlab: And running reconfigure again.
gitlab:
gitlab: For a comprehensive list of configuration options please see the Omnibus GitLab readme
gitlab: https://gitlab.com/gitlab-org/omnibus-gitlab/blob/master/README.md
gitlab:

gitlab: GitLab now ships with a newer version of PostgreSQL (9.6.1), and will be used
gitlab: as the default in the next major relase. To upgrade, RUN THE FOLLOWING COMMANDS:

sudo gitlab-ctl pg-upgrade

gitlab: For more details, please see:
gitlab: https://docs.gitlab.com/omnibus/settings/database.html#upgrade-packaged-postgresql-server
gitlab:
It looks like GitLab has not been configured yet; skipping the upgrade script.

/etc/gitlab/gitlab.rb中的external_url
修改 external_url=http://zaogit.netplusw.com:8081/
nginx['listen_port'] = 8081

sudo gitlab-ctl reconfigure




https://mirror.tuna.tsinghua.edu.cn/help/gitlab-ci-multi-runner/
发邮件服务器是否需要配置？
https://docs.gitlab.com/omnibus/settings/smtp.html

换了域名需要重新设置runner



//启动运行，以及查看状态
sudo gitlab-ctl start //stop
sudo gitlab-ctl status

rsync命令
/usr/bin/rsync --no-detach --daemon --config /etc/rsyncd.conf &
加入启动脚本.profile
注意配置中的密码文件mod是600

git ci测试：
http://zaotest.netplusw.com/
http://zaogit.netplusw.com:8081/zao/zaotest.netplusw.com.git
sudo visudo
gitlan-runner ALL=(ALL) NOPASSWD: ALL
www-data ALL=(ALL) NOPASSWD: ALL

## strongloop PM
loopback-connector-sqlite3 must be installed to use the sql backend
npm install -g loopback-connector-sqlite3 --registry=https://registry.npm.taobao.org
http://strong-pm.io/prod/
https://docs.strongloop.com/display/SLC/Setting+up+a+production+host#Settingupaproductionhost-UpgradeProcessManager
/etc/init/strong-pm.conf 修改运行uid和gid
npm install -g strong-pm
$ sudo sl-pm-install
$ sudo /sbin/initctl start strong-pm
npm install -g strong-pm --registry=https://registry.npm.taobao.org

docker安装
https://docs.docker.com/engine/installation/linux/ubuntulinux/
https://docs.strongloop.com/display/SLC/Setting+up+a+production+host?_ga=1.152024698.251892147.1482769248#Settingupaproductionhost-InstallandrunusingDocker
curl -sL https://strong-pm.io/docker.sh | sudo bash -s STRONGLOOP_PM_HTTP_AUTH=zaostrong:Zaoyi2017
/usr/local/bin/nsenter和docker-enter 都从其他bce中拷贝
使用docker需要修改mongdb 的地址

docker-enter strong-pm-container

slc ctl -C http://zaostrong:****@180.76.163.142:8701/
slc deploy -s  1 http://zaostrong:****@180.76.163.142:8701/
slc deploy -s "zaoErppapi" http://zaostrong:****@180.76.163.142:8701/

slc deploy -s 1 http://180.76.163.142:8701/
slc ctl --control http://180.76.163.142:8701/

wget https://deb.nodesource.com/setup_6.x
sudo apt-get install nodejs

npm install loopback-connector-mongodb --save

## 配置rabbitMQ stomp
——安装rabbitMQ，注意版本，不要太低，默认stable版本为3.2.4
最新版本为3.6.6.1，APT版本RabbitMQ 3.6.3
http://www.rabbitmq.com/install-debian.html
使用test main版本。之前用了stable被安装了3.2.4
可以用rabbitmqctl status查看版本

默认配置
https://github.com/rabbitmq/rabbitmq-server/blob/stable/docs/rabbitmq.config.example

———
http://www.rabbitmq.com/management.html
rabbitmq-plugins enable rabbitmq_management
修改配置文件中的
[{rabbit, [{loopback_users, []}]}]. 这个决定了所有的rabbit的账号，都为guest／guest，否则外网无法登录

[
  ...
  {rabbitmq_management, [{listener, [{port, 12345}]}]},
  ...
]

默认账号为guest／guest.需要修改
删除guest，添加新用户。
zao/ ***** 管理员
erppuser/ ***** policymaker
erppbit/ **** policymaker
也可以用命令来添加和删除用户。http://www.rabbitmq.com/man/rabbitmqctl.1.man.html#delete_user
创建用户的时候，需要选择虚拟主机的子目录。

——
http://www.rabbitmq.com/stomp.html
http://www.rabbitmq.com/web-stomp.html
web stomp和stomp不同，端口不同

rabbitmq-plugins enable rabbitmq_stomp

	▪	配置文件：/etc/rabbitmq/rabbitmq.config 默认可能没有，需要新建，可以抄下examle的默认配置.
	▪	在配置文件中找到rabbitmq_stomp栏。修改port和账号.
/var/lib/rabbitmq/mnesia/rabbit@instance-m30yzz9t-plugins-expand/rabbitmq_web_stomp-3.2.4/ebin/rabbitmq_web_stomp.app:              {env,[{port,15674}]}
stomp的默认值在上面这个文件中。

[
  {rabbitmq_web_stomp, [{port, 12345}]}
].
[
  {rabbitmq_web_stomp,
      [{tcp_config, [{port, 12345}]}]}
].
[
  {rabbitmq_web_stomp,
      [{ssl_config, [{port,       15671},
                     {backlog,    1024},
                     {certfile,   "path/to/certs/client/cert.pem"},
                     {keyfile,    "path/to/certs/client/key.pem"},
                     {cacertfile, "path/to/certs/testca/cacert.pem"},
                     {password,   "changeme"}]}]}
].
	▪	ssl支持
http://www.rabbitmq.com/ssl.html
先配置好rabbitmq的ssl，然后在rabbitmq_stomp 开启ssl 监听
{rabbitmq_stomp, [{tcp_listeners, [61613]},
                    {ssl_listeners, [61614]}]}   

	▪	修改user账号
1/ 默认账号
[
  {rabbitmq_stomp, [{default_user, [{login, "guest"},
                                    {passcode, "guest"}]}]}
]

2/ 新建帐号

3/ ssl指定用户

	▪	队列
离线消息：Durable Topic Subscriptions
队列长度限制：	Using Policies with STOMP
•	Queue length limits
rabbitmqctl set_policy stomp-queues "^stomp-" '{"max-length":1000}' --apply-to queues
Note that only one policy is applied to a queue at a time, so to specify multiple arguments (e.g. queue length limit and dead lettering) one needs to put them into a single policy.
rabbitmqctl set_policy stomp-queues "^stomp-" '{"max-length-bytes":1000000}' --apply-to queues


在queue声明的时候可以设置：
x-max-length
x-max-length-bytes

也可以用上面的命令来设置。
也可以通过web management页面去配置


	▪	配置完后使用http://www.rabbitmq.com/production-checklist.html
来检查是否能产品化。重点关注几点：
1/ virtual host 对于多个业务，可以不用／根目录主机。 —》问题：怎么一个server管理多个virtual host呢？
不同的客户弄一个host，在connect的时候取一个名字，比如/erppzao
2/ user access right
3/ tls ，ssl 加密通道
	▪	的


## mongodb:
https://docs.mongodb.com/manual/administration/security-checklist/
安全
开启mongodb server的认证：
https://docs.mongodb.com/manual/tutorial/enable-authentication/
Re-start the MongoDB instance with access control.
Re-start the mongod instance with the --auth command line option or, if using a configuration file, the security.authorization setting.
mongod --auth --port 27017 --dbpath /data/db1

配置文件
https://docs.mongodb.com/manual/reference/configuration-options/#security.authorization

==================================



http://design.netplusw.com/

## RabbitMQ+STOMP
{tcp_listeners, [9672]},

http://b.netplusw.com:15670

http://www.rabbitmq.com/web-stomp.html
Destinations
The STOMP specification does not prescribe what kinds of destinations a broker must support, instead the value of the destination header in SEND and MESSAGE frames is broker-specific. The RabbitMQ STOMP adapter supports a number of different destination types:
	•	/exchange -- SEND to arbitrary routing keys and SUBSCRIBE to arbitrary binding patterns;
	•	/queue -- SEND and SUBSCRIBE to queues managed by the STOMP gateway;
	•	/amq/queue -- SEND and SUBSCRIBE to queues created outside the STOMP gateway;
	•	/topic -- SEND and SUBSCRIBE to transient and durable topics;
	•	/temp-queue/ -- create temporary queues (in reply-to headers only).
	•	
stomp例子的目录：
/var/lib/rabbitmq/mnesia/rabbit@instance-m30yzz9t-plugins-expand/rabbitmq_web_stomp_examples-3.2.4/priv

http://b.netplusw.com:15670/web-stomp-examples/erpp-example.html


use erppdb
db.erppdb.save({"initdb":1})
use admin
db.createUser({user: "adminUser",pwd: "******", roles:['userAdminAnyDatabase']})

db.createUser({user:'npwerppadmin', pwd:'*******', roles:['readWrite']})
db.updateUser('npwerppadmin',{roles:['readWrite']})

## Robomango连接管理mongodb
sudo service mongod stop
db.runCommand({usersInfo:"npwerppadmin"})
http://strong-pm.io/prod/#npm-install

## Deploy

sudo nohup node .
npm install -g pm2 --registry=https://registry.npm.taobao.org
https://app.keymetrics.io/#/
https://app.keymetrics.io/#/bucket/58540bdeb7a97336f40e01eb/dashboard?server_name=.%2Fserver%2Fserver.js&app_name=server

pm2 link n0xrn2mwa23zrsg r2srvg2pw6dz98p

slc ctl --control http://strong.netplusw.com:8701/

slc deploy -s 1 http://b.netplusw.com:8701/
slc ctl --control http://b.netplusw.com:8701/
slc deploy -s 1 http://strong.netplusw.com:8701/
sudo /sbin/initctl start strong-pm 
slc deploy -s 2 http://strong.netplusw.com:8701/

## OTHER
markdown格式转html
sudo tocmd_local -f README.md
