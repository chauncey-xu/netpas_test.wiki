# 软件连接问题
软件连接过程中，分为 5 步：

| 序号 | 工作 | 界面百分比 |
| :----: | :---- | :----: |
| 1 | [info 接口](inf_info) | 5% |
| 2 | DNS 解析 | 10% |
| 3 | 查询指向信息 | 25% |
| 4 | 配置 VPN 系统 | 40% |
| 5 | 通知系统 VPN 连接 | 55% |

当执行到每一步的时候，界面中的圆环会旋转到相对百分比的位置。

圆环旋转例图：

| info接口 | 通知系统VPN连接 |
| :---: | :---: |
| <img src="images/wiki/connection-info" width=320> | <img src="images/wiki/connection-vpn" width=320> |

----
## 功能概述

### info 接口
目的是在连接软件以前，验证一下用户的相关数据信息，例如 GearID RegID 是否匹配，当前流量值、NB 值等内容。

若在这个接口的访问过程中出现问题，绝大部分情况，是用户的本地网络不通导致的。

当然若大规模出现这样的问题，说明公司的核心控制系统有问题，立刻通知运维、系统部门进行检查。

### DNS 解析
目的是获取，用户本地的网络中，应该从哪些指向系统中获取数据。用户所处的运营商不同，将跟不同的指向系统进行通讯。

这个操作过程中，很少出现故障。

若出现故障，有可能是用户本地的 DNS 服务器不解析我们的域名导致。

若大规模出现这个问题，可能是公司的 DNS 服务器存在问题，立刻通知系统部门进行检查。

当出现问题时，用户界面中会看到 ``` 百年难遇的DNS问题，找客服吧``` 这个错误提示。

### 查询指向消息
用户根据当前位置，找指向系统，查询自己应该连接到那个公司的接入节点当中，能够获得最佳效果。

当用户本地的位置，我们无法识别的时候，用户将看到 ```你不在云墙覆盖范围，客服可以帮你``` 的软件内提示信息，请收集用户所在的地区、运营商和 IP 地址，通知数据部门进行这个地区的加速网络覆盖。

### 配置 VPN 系统
根据指向系统拿到的相关结果，配置 iOS 系统当中的 VPN 连接部分内容。

这个部分，一般都是本地配置，除非用户的手机系统奔溃，或者由于用户手机已经越狱，我们的操作被其他第三方软件控制、拦截、销毁，一般不会出现问题。

### 启动系统 VPN
通知系统 VPN 服务启动，也就是连接加速服务。

若这个位置出现问题，有可能是用户本地的问题。

若一个区域的用户都出现这个问题，请通知运营部门，查看相关地区的加速接入节点是否正常。

若大面积的出现这个问题，请立刻通知系统部门，检查公司的核心系统。

----
## 连接中 LOG 日志内容解读
在整个的连接过程当中，客户端软件的 LOG 会一直记录相关的过程，输出的模块名称为 ```[Connector]``` ```[Homeviewcontroller]```。可以在 LOG 中找到相关内容，详细分析连接过程是否存在任何问题。

### 连接状态展示
在 LOG  当中记录的状态，比客户端软件 UI 展现的步骤会多一些。例如下面是一个 LOG 范例说明显示的状态值内容

    001733  [HomeViewController] Conntector status changed: 1


| 状态编号 | 工作 | 详细说明 |
| :----: | :----: | :---- |
| 0 | 没有连接加速 | |
| 1 | 启动 info 接口查询 | 通过info接口，获取当前账户信息 |
| 2 | 进行 DNS 解析 | 解析red.netpas.net.cc域名，获取指向服务器地址 |
| 3 | 发送指向请求 | 建立指向服务器连接 |
| 4 | 配置系统 VPN | 更新系统VPN配置文件，|
| 5 | 等待系统VPN配置响应 | 等待系统VPN配置文件修改完成，并进行加速网络连接 |
| 6 | 等待重新连接 | 软件重新连接有一个冻结周期，在这个期间会看到这个状态信息 |
| 7 | 已经连接加速 | |

### 连接过程中的错误
在连接过程总可能会出现一些错误，也是以编号的形式展现出来的。

    090500  [Connector] Connecting failed in status: 7, error code: 170

| 错误编号 | 描述 | 详细说明 |
| :----: | :----: | :---- |
| 100 | 连接超时 | 软件内可能出现“网络不通或不稳定，检查一下再试试”的错误信息 |
| 110 | 查询info信息失败 | 通过info接口远程获取账户信息失败，软件内提示“网络不通或不稳定，检查一下再试试"的错误提示 |
| 111 | 流量不足，无法连接 | 软件内出现“流量用完了嘢，再买一些吧”的错误提示 |
| 120 | DNS解析失败 | 软件内出现”百年难遇的DNS问题，找客服吧“的错误提示 |
| 130 | 指向请求 | 指向服务器连接失败，软件内提示"网络不通或不稳定，检查一下再试试"的错误提示 |
| 131 | IP地址未覆盖 | 用户所在IP地址不在覆盖范围内，软件内出现“你不在云墙覆盖范围，客服可以帮你”的错误提示 |
| 132 | 更新新版本 | 软件内可能出现“有新版本了，升级后上网更爽"的错误提示 |
| 140 | VPN配置保存失败 | 保存VPN证书失败，软件内出现“配置保存失败”的错误提示 |
| 141 | Keychain错误 | 该问题可能是由于手机越狱引起的，软件内出现“系统错误，越狱手机会有这个问题”的错误提示 | 
| 150 | 管理VPN配置失败 | VPN配置证书未安装或安装失败，软件内出现“证书安装完毕，请重新连接”的错误提示 |
| 160 | VPN配置无法启动 | 通过证书启动加速服务失败，软件内出现“云墙遇到一点小问题，再试一次好吗”的错误提示 |
| 170 | VPN配置出错 | VPN证书出现错误，软件内出现“云墙遇到一点小问题，再试一次好吗”的错误提示 |


### LOG 文件范例
下面的 LOG 内容是一个完全顺畅的连接记录过程：

```
001733  [Connector] Start connecting process...
[开始建立连接]
001733  [HomeViewController] Conntector status changed: 1
[启动info接口查询]
001733  [APIClient] Request started: POST https://m.netpas.cc/ios13/info.htm
[info接口建立连接]
001733  [APIClient] Request body: {"gid":"132221417","rid":"27524174"}
[上传当前客户端内账号信息]
001733 *[APIClient] Request completed: [200], https://m.netpas.cc/ios13/info.htm
[获取info接口信息]
001733 *[APIClient] Response body: {"status":0,"gid":132221417,"rid":27524174,"error":"","name":"xcq6119","bind":1,"flow":6209651681,"nb":148,"friend":0,"threshold":52428800,"overdate":0,"keepalive":5,"timeout":5}
[从服务端获取当前账号中信息，包括：GearID，RegID，账号名，流量，NB数值，推荐数]
001733  [HomeViewController] Conntector status changed: 2
[进行DNS解析，解析域名：red.netpas.net.cc]
001733  [Connector] DNS Resolve result: (
    "112.90.241.8",
    "121.14.211.6",
    "183.247.178.212",
    "211.80.157.118"
)
[red.netpas.net.cc的解析结果]
001733  [HomeViewController] Conntector status changed: 3
[向解析出来的服务器地址发送探测包]
001733  [Connector] Received from 183.247.178.212:80 <3300e1f3 03000021 103baa78 6a1f000c e4b8ade5 9bbde58c 97e4baac 0ce4b8ad e59bbde7 94b5e4bf a10642ca 01014a01 000000>
[同最优指向服务器进行通讯，并上传和获取指向服务信息]
001733  [Connector] Require version: 1.2.1.0
[当前软件版本号]
001733  [Connector] VPN Server IP address: 106.120.170.59
[指向服务器分配的加速接入点服务器IP地址]
001733  [HomeViewController] Conntector status changed: 4
[配置当前系统中，VPN证书的信息]
001733  [Connector] Setup NEVPNManager protocol with server address: 106.120.170.59
[VPN证书的serverIP地址修改为106.120.170.59]
001733  [Connector] Save NEVPNManager config successfully
[vpn证书保存成功]
001733  [HomeViewController] Conntector status changed: 5
[等待连接VPN服务器]
001733  [Connector] NEVPNManager status changed: Connecting
[VPN server连接中]
001734  [Connector] NEVPNManager status changed: Connected
[VPN server连接完成 ]
001734  [HomeViewController] Conntector status changed: 7
[软件当前为加速连接状态]
001736  [Connector] Manual stop connection.
[手动断开当前加速连接连接]
001736  [HomeViewController] Conntector status changed: 0
[加速连接断开]
001736  [Connector] NEVPNManager status changed: Disconnecting
[VPN server 断开中]
001737  [Connector] NEVPNManager status changed: Disconnected
[VPN server 断开]
```

下面的 LOG 内容出现了 查询info接口失败 的问题：

```
022708  [Connector] Start connecting process...
[开始建立连接]
022708  [HomeViewController] Conntector status changed: 1
[启动info接口查询]
022708  [APIClient] Request started: POST https://m.netpas.cc/ios13/info.htm
[info接口建立连接]
022708  [APIClient] Request body: {"gid":"48349833","rid":"27880033"}
[上传当前客户端内账号信息]
022722 *[APIClient] Request completed: [0], https://m.netpas.cc/ios13/info.htm
[查询info接口失败]
022722 *[APIClient] Request failed: 请求超时。
[失败原因，请求超时]
022723  [Connector] Connecting failed in status: 1, error code: 100
[查询info接口失败，错误编码：100]
```
