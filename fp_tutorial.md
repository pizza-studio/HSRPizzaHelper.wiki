# 使用Stream抓包获取米游社设备指纹的具体步骤

> 感谢QQ群友@枫洛萧👁 ω 👁为我们编写本教程。

## 	前提步骤（下载）

1. 在App Store下载[Stream](https://apps.apple.com/app/id1312141691)

2. 打开Stream，并点击开始抓包，如果你是第一次使用，请查看以下步骤

## 	第一次打开后步骤

（如果不是第一次打开可跳过此步骤转到：<a href="#正式步骤">正式步骤</a>）

1. 打开stream后点击开始抓包，提示需要安装VPN配置

<img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1237.PNG" alt="安装VPN" style="zoom:25%;" />

2. 点击允许后输入密码
3. 提示安装证书

<img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1239.PNG" alt="安装证书" style="zoom: 25%;" />

4. 跳转**Safari**，允许后点击右上角安装

<img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1241.PNG" alt="在Safari安装" style="zoom:33%;" />

5. 打开设置-通用，关于本机，拉到最后，选择证书信任设置

<img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1247.PNG" alt="信任证书" style="zoom:33%;" />

6. 找到已经安装的证书，允许，返回stream后提示设置成功：CA证书已经安装且信任后即可完成

<img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1250.PNG" alt="允许证书" style="zoom:33%;" />

## 正式步骤

- ### Stream抓包

  1. 点击开始抓包。
  
  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1251.PNG" alt="开始抓包" style="zoom:33%;" />

  2. 找到米游社，我的，找到中间红色框位置，点击。
  
  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1711.PNG" alt="进入米游社" style="zoom: 25%;" />

  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1712.PNG" alt="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1712" style="zoom:25%;" />

  3. 返回Stream，停止抓包，找到抓包历史，点击第一个（顺序是从新到旧）

  4. 找到`https://api-takumi-record.mihuyo.com`的域名（有很多，理论上都可以使用），点进去，找到请求，请求头部中找到`x-rpc-device_fp`，这个就是你的设备指纹。
  
  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1252.PNG" alt="找到抓包链接" style="zoom:25%;" />

  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1255.PNG" alt="找到设备指纹" style="zoom:25%;" />

- ### 在星铁披萨小助手输入请求后的指纹

  1. 打开星铁披萨小助手，右下角设置，头部选项（账号管理）
  
  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1715.PNG" alt="找到帐号" style="zoom:25%;" />

  2. 找到你需要填入指纹的账号，点击
  
  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1716.PNG" alt="找到帐号" style="zoom:25%;" />

  3. 找到账号详情，点击，最后一项就是设备指纹，填入在Stream上获取到的就行
  
  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1717.PNG" alt="填入信息" style="zoom:25%;" />

  <img src="https://hsr.ophelper.top/img/stream-package-capture-tutorial/IMG_1718.PNG" alt="填入信息" style="zoom: 25%;" />