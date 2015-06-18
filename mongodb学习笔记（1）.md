# 一、前言

# 二、简介

# 三、安装配置
    当前用的版本为3.0.4(官网下载地址：https://www.mongodb.org/downloads)。
    1、下载window版本后，在d盘创建mongodb目录，软件安装于该目录下。同时建立一个data目录，作为数据库存放的根目录。
    2、为了使数据库保存在data目录下，还要通过命令行进行如下操作：
      D:\> cd D:\mongodb\bin
      D:\mongodb\bin>mongod --dbpath d:\mongodb\data
      命令行将会输出一大堆东西，同时data目录下也生成了一下文件，这样表示已关联成功data目录作为数据库存放的根目录。
    3、指定日志输出文件路径
      D:\mongodb\bin>mongod --logpath D:\mongodb\log\mongodb.log
    4、将mongodb服务器作为window服务器运行
      D:\mongodb\bin>mongod --bind_ip 127.0.0.1 --logpath D:\mongodb\log\mongodb.log
      --logappend --dbpath D:\mongodb\data --port 27017 --serviceName mongodbService 
      --serviceDisplayName mongodbService --install
     参数	         描述
    --bind_ip	         绑定服务IP，若绑定127.0.0.1，则只能本机访问，不指定默认本地所有IP
    --logpath	         定MongoDB日志文件，注意是指定文件不是目录
    --logappend	         使用追加的方式写日志
    --dbpath	         指定数据库路径
    --port	         指定服务端口号，默认端口27017
    --serviceName        指定服务名称
    --serviceDisplayNam	 指定服务名称，有多个mongodb服务时执行。
    --install	         指定作为一个Windows服务安装。
    5、进入MongoDB后台管理，你需要先打开mongodb装目录的下的bin目录，然后执行mongo.exe文件，MongoDB Shell是MongoDB自带的       
       交互式Javascript shell,用来对MongoDB进行操作和管理的交互式环境。
       在浏览器输入：http://localhost:27017/，可以看到如下提示：
       You are trying to access MongoDB on the native driver port. For http diagnostic access, add 1000 to the    
       port number 

　　如此，MongoDB数据库服务已经成功启动了。
    (注：再次启动mongodb服务器的时候，有可能会报错， Failed to connect to 127.0.0.1:27017，可能是数据库被锁住了，这时候   
     可以到之前设置存放数据库的根目录下删除.lock文件，然后重新设置一次根目录路径地址即可。)


# 四、总结