# 附加信息回传接口
这个接口用于回传服务器一些客户端收集的用户相关数据内容。

接口位置：https://m.netpas.cc/ios13/pushmore.htm

## Input
```
{
  gid : (int) GearID
  rid : (int) RegID
  push: (string) [Optional] Apple Push APNs Token，若要清除这个参数，请设定空字符串
  ip  : (string) [Optional] 客户端本地拿到的 IP 地址
}
```

相关内容
 * `push` : 若用户分配了 PUSH 消息给客户端软件，那么回传用户的 TOKEN 用于推送消息；若用户取消权限，那么回传空字符串，清除这个 Token
 * `ip`   : 若设备是连接的数据网络，那么需要读取设备本地拿到的 IP 地址，用于运营商鉴权使用，这个数据需要在每次连接成功后，判断环境调用，客户端可以当结果一定成功

## Output
```
{
  status: (int) 返回状态
  error : (string) 错误文本
  gid   : (int) GearID
  rid   : (int) RegID
}
```

## 状态值 `stats`
此接口有如下自定义错误信息

| 错误编号 | 软件提示 | 详细描述 |
| :----: | :---- | :---- |
| 101 |  | PUSH 内容设定失败，客户端不做任何提示，只是内部知道还需要再下个周期提交相同数据即可 |
| 102 | | ip 内容设定失败，客户端不需要做任何提示 |
