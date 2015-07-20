1、安装JDK
```
http://www.oracle.com/technetwork/java/javase/downloads/index.html
```

2、安装android sdk tools并设置环境变量ANDROID_HOME
http://pan.baidu.com/s/1kToZVL1
打开sdk manager下载android 4.4.2 平台(API 19)
完整的android sdk相关资料请访问：http://www.androiddevtools.cn/

3、下载node.js
```
https://nodejs.org/
```
4、下载git
```
http://git-scm.com/download/win
```

5、下载ant并配置环境变量ANT_HOME
```
http://ant.apache.org/bindownload.cgi
```

6、下载phonegap版本，这里注意版本号,npm默认的安装的phonegap版本较低，会导致cantk-runtime编译不过。
```
npm install -g phonegap@4.2.0-0.24.2 
```

如果碰到shasum check failed问题，可能是下载过程中有东西受损，请更换国内的镜像源后重试：
```
npm config set registry "http://registry.cnpmjs.org"
```

7、更改PATH环境变量，将ANDROID_HOME和ANT_HOME追加进去
```
%ANT_HOME%\bin;%ANDROID_HOME%\platform-tools
```

8、接下来的步骤与linux下大同小异：
```
phonegap create RedHat com.tangide.redhat RedHat
cd RedHat
phonegap platform add android
cd www
rm * -rf
unzip ..\redhat.zip
cd ..
phonegap plugin add https://github.com/drawapp8/cantk-runtime.git
phonegap prepare android -d
phonegap build android -d

```