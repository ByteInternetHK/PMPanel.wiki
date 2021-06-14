### 本教程默认认为你已经安装好aapanel或者宝塔

- 安装nginx
- 安装mysql
- 安装redis
- 安装supervisor

---
#### 前端

1. 添加主站网站(顺便添加一个数据库),修改nginx配置如下

```
location / {
  try_files $uri $uri/ /index.html;
}

location /admin/ {
  try_files $uri $uri/ /admin/index.html; 
}

location /api/ {
  # 解决springboot中获取远程ip的问题
  proxy_pass http://127.0.0.1:8080/;
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_http_version 1.1;
  proxy_set_header Connection "";
}

```

2. 将user page & admin page的前端文件上传至网站目录下

3. 访问主站域名,可以打开登录界面(eg:http://example.com, http://example.com/admin) 即成功
---
#### 数据库

1. 在数据库中导入sql文件

---

#### 后端

1. 在linux shell下安装jdk环境,可以参考如下命令

```
mkdir /usr/java
cd /usr/java
wget https://github.com/frekele/oracle-java/releases/download/8u212-b10/jdk-8u212-linux-x64.tar.gz
tar -zxvf jdk-8u212-linux-x64.tar.gz

vi /etc/profile

export JAVA_HOME=/usr/java/jdk1.8.0_212
export PATH=$PATH:$JAVA_HOME/bin

source /etc/profile

ln -s /usr/java/jdk1.8.0_212/bin/java /sbin/java

```

全部执行完后 执行 
`java -version`
查看是否配置jdk成功

显示java版本号即为成功

2. 上传后端panel.jar和application.properties文件至服务器目录（eg: /usr/local/panel/文件夹下,没有的话,就 mkdir /usr/local/panel）

3. 配置application.properties

4. 在该目录下执行java -jar panel-xxx.jar 看后端运行是否报错,若无错误,在宝塔里配置一下supervisor即可

---

搭建完成以后, 默认注册的第一个用户为管理员用户

---

webapi的配置与pmpanel差不多,webapi是9090端口,pmpanel是8080端口
webapi的网站的nginx修改如下:
```
location / {
  # 解决springboot中获取远程ip的问题
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_pass http://127.0.0.1:9090/;
  proxy_http_version 1.1;
  proxy_set_header Connection "";
}
```