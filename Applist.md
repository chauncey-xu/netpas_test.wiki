# 加速应用列表
此界面展示我们提供加速的 APP 列表与本机 APP 列表匹配的结果内容。

远程推送的结果内容是否在本机安装，使用 URL Schemes 来进行判断。

iOS9 当中，已经对 URL Schemes 的使用做了限制，后面有 [专门的设定](#%E9%92%88%E5%AF%B9-ios9-%E7%9A%84%E6%94%B9%E9%80%A0) 对其做出说明。

## UI
当用户没有启动加速的时候，界面如下图所示。

<img src="images/wiki/apps-no.png" width=280> <img src="images/wiki/apps-no-open.png" width=280>

当前网络加速没有连接，所以所有的 APP 图标都有一个暗色的蒙版，提示用户还没有启动加速。并且顶部的描述文字，也是提示用户需要连接加速后，才对下面的 APP 能够起到加速作用。

另外，列表中的每个 APP 图标都可以进行点击操作，若连接加速后，点击应该通过 URL Schemes 打开指定的 APP。而当没有启动加速的时候，应该给出一个对话框提示用户启动网路加速，类似上面右图所示。

<img src="images/wiki/apps-booster.png" width=280>

当启动网络加速以后，用户在这里看到的界面就入上图所示，所有的 APP 图标有一个被点亮的效果。

## 获取可加速 APP 列表
接口位置：https://m.netpas.cc/ios13/applist.htm

### Input
```
{
  gid    : (int) GearID
  rid    : (int) RegID
  version: (int) Unix-timestamp 一个列表最后更新的时间戳，用于确认是否需要更新列表内容
}
```

若第一次获取远程的 APP 列表，那么 `version` 参数应该给出一个 0。

### Output
```
{
  status : (int) 返回状态
  gid    : (int) GearID
  rid    : (int) RegID
  error  : (string) 错误文本信息
  base   : (string) 下载 APP ICONs 的基础 URL
  version: (int) 当前列表的更新时间戳
  list   : (JSON) [{ 可加速 APP 列表
    id : (int) APP 编号
    url: (string) 此 APP 的 URL Schemes 列表，请注意这个内容可能为空
  }],
  tips   : (JSON) {  界面的相关提示内容
    normal  : (string) 未加速时顶部提示文本
    boosted : (string) 加速成功后顶部提示文本
    bottom  : (string) 底部提示文本列表，需要能够支持 “\n” 换行
    norun   : (string) 没有加速时，点击 APP 图标给出的提示
    noinstall: (string) 加速后，无法打开指定 APP 给出的提示信息
  }
}
```

请注意，若需要更新本地 APP 列表，客户端软件需要保存接口返回的 `version` 参数，以降低远程服务器的读取压力。
通过 `base` + `list.id` + .png 可以得到下载对应 APP 的 ICON 的 URL 路径。

`list.url` 为调用这个 App 的 URL Schemes 串，若这个 APP 没有这个内容，则这个串为空。目前针对这个空串的处理方式，跳过即可。

### 状态值 `status`
此接口有自定义的成功消息

| 消息编号 | 说明 | 详细描述 |
| :----: | :---- | :---- |
| 1 | 本地是最新数据 | 客户端不需要更新任何内容 |

## 回传 APP 状态接口
这个接口用于回传，用户设备中，针对提供加速的 APP 哪些用户已经安装了，哪些曾经识别安装后已经卸载了。

接口位置：https://m.netpas.cc/ios13/pushapp.htm

### Input
```
{
  gid    : (int) GearID
  rid    : (int) RegID
  install: (JSON) [{ 新安装 APP 列表
    (int) APP 编号，从应用列表接口中获得
  }]
  remove : (JSON) [{ 以删除 APP 列表
    (int) APP 编号
  }]
}
```

请注意，这里使用的 APP 编号，是通过 [应用列表接口](#%E8%8E%B7%E5%8F%96%E5%8F%AF%E5%8A%A0%E9%80%9F-app-%E5%88%97%E8%A1%A8) 中 `list.id` 获得的。

`install` 和 `remove` 参数中的列表没有项目名称，一个参数就是一个 ID。

### Output
```
{
  status: (int) 返回状态
  gid   : (int) GearID
  rid   : (int) RegID
  error : (string) 错误文本信息
}
```

### 返回值 `status`
此接口没有任何特殊的成功或者失败的返回状态

## 针对 iOS9 的改造
在 iOS9 目前的预览版本中，对 URL schemes 的使用做出了限制。所以针对这个版本需要做一些改造内容。

 * 尽量减少客户端软件中的 URL Schemes 的判断调用；
 * 本接口中，APP 内容直接列表出来，而不做任何是否拥有的判定；
 * 当加速启动后，点击一个图标，他没有一个对应的 APP 在系统中能够启动，那么给出一个提示信息，文本内容使用 `tips.noinstall` 的参数内容；这个操作不需要做 iOS 版本限制；
 * 其他这个界面中的功能保持不变；
