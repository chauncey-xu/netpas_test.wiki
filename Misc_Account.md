# Netpas 账户结构
Netpas 的账户系统分为两级。

<img src="images/wiki/account-struct.png" width=400>

 * 一个注册账户可以对应多个设备账户；
  * 一般使用 RegID 标记一个注册账户
  * 使用 GearID 标记一个设备账户
 * 一个 GearID 同一时间只能对应一个 RegID，但是可以在不同的 RegID 之间切换
 * GearID 是对应设备的，正常情况下一个设备只有一个 GearID，除非用户清除软件本身数据或者其他非法手段进行替换；

## 数据关联
### Reg 包含内容
<img src="images/wiki/account-reg.png" width=400>

用户的所有支付记录、推荐朋友等相关内容，均保存在 RegID 对应的记录当中。这些记录内容并不会伴随 GearID 的迁移而转移，他们称之为“固定性数据”。

并且，用户的 NB 值和可使用的流量数据等内容，也是记录在 Reg 对应的记录当中。但是这些内容，会有条件的伴随 Reg 内部 GearID 的迁移而改变，他们称之为“可移动数据”。

### Gear 包含内容
<img src="images/wiki/account-gear.png" width=400>

针对一个设备相关的数据信息会保存在 GearID 对应的记录当中。这些内容并不会伴随 GearID 的迁移而产生任何改变。

目前已知记录的内容有，用户的连接记录、设备中安装的 APP 记录、Apple Push Token、设备型号 等相关内容。

## 账户迁移
### 账户初始化
在用户新装软件后，客户端软件会判断 KeyChain 中是否有以前的数据，若没有说明用户是一个新用户。

对于老用户，从 KeyChain 中获取数据，直接继续使用即可。

对于新用户，客户端收集设备中的相关信息，发送到服务器端直接注册当前设备，生成 GearID。这时系统会直接给这个 GearID 生成一个对应的 RegID。
这个 RegID 对应的用户名是一个自动生成的用户名，并不需要显性的提供给用户。这个 RegID，命名为 OrgRegID。

### 绑定
一个 GearID 可以通过绑定这种操作，关联到一个注册的 RegID 账户当中。
 * 若 GearID 要进行绑定操作，那么需要他当前正在关联 OrgRegID 账户，若已经关联在一个正常的 RegID 当中，那么需要先进行解绑操作，才能继续。用户是否是这个状态，可以通过 [[info|inf_info]] 接口的返回值进行判断。
 * 当 GearID 绑定到一个 RegID 当中时，这个 GearID 当前对应的 OrgRegID 当中的所有可移动数据将会转移到新的 RegID 当中。

### 解绑
一个 GearID 可以主动的离开一个 RegID 的关联，返回到自己注册时的 OrgRegID 账户当中。
 * 只有 GearID 目前关联的是一个正常的 RegID 的时候，才能进行解绑操作。同样可以通过 [[info|inf_info]] 接口的返回值进行判断。
 * 当 GearID 解绑时，若他不是这个 RegID 最后一个账户，那么他将不会带走任何可移动数据。若是，则会带走所有的可移动数据。
 * 当解绑时，这个 RegID 下面还有其他的 GearID，但是当前的 GearID 是这个 RegID 当前关联的所有 GearID 中最后一个具备管理员权限的 GearID 时，将不能解绑。

### 群组与管理员
多个 GearID 可以关联在一个 RegID 账户当中，这样对于 RegID 其实就形成了一个群组的状态。

当用户知道 RegID 的用户名和密码的时候，就可以通过登录来关联到这个已经存在的 RegID 当中。因为 OrgRegID 的用户名是不显示给用户的，并且密码是一个随机内容用户也未知，所以不可能主动登录到一个 OrgRegID 当中。

群组形成后，就存在对这个群组管理的问题，所以对于一个 RegID 中关联的 GearID 就会有一个“管理员”状态。在如下条件下，一个 GearID 可以在一个 RegID 关联的 GearID 群组中成为管理员。
 * 一个 GearID 通过注册一个 RegID，那么他自然而然就成为了这个 RegID 代表的群组的管理员
 * 一个 GearID 通过账户的用户名密码，登录到这个账户中，那么他将成为这个 RegID 的管理员
 * 一个具备管理员的 GearID 可以设置同一个 RegID 群组中的另一个 GearID 的管理员权限
 * 当一个管理员离开了 RegID 的群组，那么他的管理员权限自动取消

管理员权限的操作：
 * 能够设定另外一个 GearID 为管理员
 * 能够取消另外一个 GearID 的管理员权限
 * 能够将一个 GearID 从 RegID 群组中移除

## 其他说明
### 连接记录
GearID 的连接记录当中，每个记录都保存了，连接时对应的 RegID。当 GearID 进行转移时，这些连接记录中的 RegID 并不会随之改变。这样我们依然能够通过连接记录计算出每个 RegID 整体的流量消耗情况。
