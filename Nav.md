# 导航条
导航条部分，并不使用 iOS 的标准部分进行展示。并且考虑到在 iPad 界面中的尺寸问题，iPhone 的导航条和 iPad 的导航条是不同的。

 * iphone
  - 主屏导航条

<img src="images/wiki/nav-iphone.png" width=320>

  - 其他屏幕导航条

<img src="images/wiki/nav-iphone-other.png" width=320>

  - 任务界面导航条

<img src="images/wiki/nav-iphone-share.png" width=320>

 * iPad
  - 主屏导航条

<img src="images/wiki/nav-ipad.png" width=480>

  - 其他屏幕导航条

<img src="images/wiki/nav-ipad-other.png" width=480>

  - 任务界面导航条

<img src="images/wiki/nav-ipad-share.png" width=480>

在导航条中，我们可以将其分为三个部分的内容：
 * 返回箭头，在首屏没有，但是在其他的界面中都会显示出来，点击可以返回上一级界面；
 * 产品名称，在所有的界面中都显示，点击后返回上一级界面；
 * 功能按钮，首屏中全部显示，在其他界面中均不显示，只有任务列表界面会显示一个分享按钮；

针对各个功能按钮，他们点击后，会跳转到不同的位置

| 按钮 | 说明 |
| :-----: | :----- |
| 分享 | 在界面中显示分享的模块，这个模块不是一个全屏幕模块 |
| 设置 | 调用系统设置，并且定位到 Netpas 设置的部分 |

针对 iPad 界面由于设计不同，会将 iPhone 界面中的一些底部操作栏的按钮转移到导航栏中，那么相关操作与 iPhone 中完全相同。都是调取指定的界面。

## 已知问题
 * 在测试过程中，由于多次重新安装软件，当软件第一次安装以后，点击导航栏的设置图标，打开的系统设置“Netpas 云墙”部分内容，将看不到云墙的相关信息。这是一个系统 BUG，对于正常安装的用户来说，并不存在这个问题。
