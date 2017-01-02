

# 1/ mongodb 设置

/etc/mongod.conf

`net:`
  `port: 27817`
`security:`
  `authorization: enabled`

添加security之前，先添加用户权限。

创建数据库fitnessdb

`mongo --port 27817`

`use fitnessdb`

`db.fitnessdb.save({"initdb":1})`

`use admin`

`db.createUser({user: "adminUser",pwd: "******", roles:['userAdminAnyDatabase']})`

`use fitnessdb`

`db.createUser({user:'fitnessadmin', pwd:'******', roles:['readWrite']})`

`service mongod stop`

`service mongod start`

Robomango连接管理mongodb

# 2/ strongloop
slc ctl -C http://*****.netplusw.com:8701 

slc ctl -C http://****.netplusw.com:8701 create fitnessapi

service id=3

slc deploy -s  3 http://****.netplusw.com:8701

绑定https  3335 —》 http 3003

https://superbug.top:****/

npm install loopback-connector-mongodb --save


baidubce：

require('math');

`npm install baidubce-sdk`

`npm install qiniu`


qiniu https？

qiniu的cdn域名：

fitnessqiniu.netplusw.com

注意修改conf.js文件中的qiniu key

{
  "qiniuuptoken": "<PLEASE APPLY YOUR ACCESS KEY>:daNKdjGWD-pFKTFeoPzLF4fKz-U=:eyJjYWxsYmFja0JvZHkiOiJuYW1lPSQoZm5hbWUpJmhhc2g9JChldGFnKSZrZXk9JChrZXkpIiwiY2FsbGJhY2tVcmwiOiJodHRwczovL3N1cGVyYnVnLnRvcDozMzM1L2FwaS9RaW5pdWZpbGVzL2ZpbGVjYWxsYmFjazIiLCJzY29wZSI6ImZpdG5lc3NhcHAiLCJkZWFkbGluZSI6MTQ4MzM4NDEzOX0="
}

