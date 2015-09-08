# info.htm
接口提供指定用户的相关数据信息。

## Input

    {
      gid: (int) GearID
      rid: (int) RegID
    }

上述输入参数内容，全部都是必要参数。

## Output

    {
      status   : (int)    状态信息,
      gid      : (int)    GearID,
      rid      : (int)    RegID
      name     : (string) 用户名称
      bind     : (int)    用户是否已经转过注册用户,  0: 没有; 1: 转过
      flow     : (int)    剩余流量，单位 Byte,
      nb       : (int)    当前账户中的 NB
      friend   : (int)    邀请的朋友数目
      threshold: (int)    流量报警阀值，单位为 byte
      overdate : (int)    流量耗尽预期天数， 单位为天
      keepalive: (int)    HTTP 托管的超时时间，单位秒
      timeout  : (int)    HTTP 托管时，没有数据的最长时间，单位秒
    }

### 状态值 `status`

### 参数说明
下面特别说明一些特别的相关参数

#### `bind`
这个参数，说明用户是否已经登录或者注册了账户。

当用于已经登录或者注册了一个账户，那么在客户端软件中应该直接显示用户已经登录注册后的状态界面。

否则，应该给出用户登录或者注册的软件界面。


#### `threshold` 和 `overdate`
这两个参数用于控制用户的相关流量数据通知等内容。

当 `threshold` 的数值比 `flow` 数据大的时候，客户端软件将点亮主界面中的购买按钮，用于提示用户流量即将消耗完成，需要购买更多流量。

当 `overdate` 数据有数值的时候，将使用系统通知栏消息，通知用户预计在多长时间内，其流量将会耗尽。

#### `keepalive` 和 `timeout`
这两个参数用于控制 iOS8 的软件版本中的远程唤醒软件功能。目前一般这两个参数设定值是相同的。

在已知的 iOS9 系统版本中，这两个参数将被抛弃掉
