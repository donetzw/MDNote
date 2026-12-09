---
title: Win11近期更新导致T3/T6软件报错_vbajet32.dll拒绝访问错误代码0x5-CSDN博客
source: https://blog.csdn.net/qq37724861/article/details/152000643
tags: [clipped, selection]
inbox: true
captured_at: 2026-12-09T09:27:43+00:00
---


【问题现象】

近日，T6软件在登录时候有如下提示：

![](https://i-blog.csdnimg.cn/direct/1c21bed2f6fd4fe6a0801f32df243614.png)

点击固定资产模块提示：

![](https://i-blog.csdnimg.cn/direct/e71a7f0c5b7c425abff8672cff8e86b0.png)

T3软件登陆后，点击采购管理提示如下：

![](https://i-blog.csdnimg.cn/direct/bf85c8e4cccb4f0b81dc69e1b8bf5710.png)

U8早期版本也有提示

![](https://i-blog.csdnimg.cn/direct/9831e31e4efc4ffebc2ca11190ae2f6f.png)

金蝶软件也受影响

![](https://i-blog.csdnimg.cn/direct/613a5dd3447a49b08ebd7b31fb1f611b.png)

其他受影响的软件（感觉是调用Access文件的会受影响）

![](https://i-blog.csdnimg.cn/direct/f79597a01b424e25a57ad7b4a007ee3d.png)

但是我自己用VB6编写了一个测试程序，DAO和ADO方式访问含有密码的mdb，一切正常。

![](https://i-blog.csdnimg.cn/direct/35d05516c53a48dbbc0a8aac393aade1.png)

出问题的环境都是 win11 24H2，尝试卸载软件，重装，提示如下：

![](https://i-blog.csdnimg.cn/direct/0586fb2f24634e42be79384be2311f93.png)

获取该文件所有权限后，安装可以通过，但是问题依旧。

【处理过程】

查看windows更新历史记录，最后一次更新是2025-09-11，点击了解详细信息

![](https://i-blog.csdnimg.cn/direct/f9030a8748b347329b70f41bc32c04b4.png)

微软官网没找到相应的描述，在最后有个积累更新5065426的文件信息

[下载累积更新5065426的文件信息![](https://csdnimg.cn/release/blog_editor_html/release2.4.6/ckeditor/plugins/CsdnLink/icons/icon-default.png?t=Q239)https://go.microsoft.com/fwlink/?linkid=2334929](https://go.microsoft.com/fwlink/?linkid=2334929 "下载累积更新5065426的文件信息")

![](https://i-blog.csdnimg.cn/direct/1eed43c53a504e8f8334bc0687376d7a.png)

下载后查找，果然有vbajet32.dll更新，除了这个文件，还有 类 似dao360.dll，msjetoledb40.dll，可能都会导致上述的问题，所以卸载安装软件没有效果。

![](https://i-blog.csdnimg.cn/direct/8e91680d425545aaabba168d0a9b1bba.png)

卸载最近的更新，重启后，软件正常。

【后记】：应该是微软更新了相应的组件，导致软件调用Excel或者Access的时候就报错，就看厂商是否能跟进修改了。win11 25H2 已经包含了这些更新，换句话说，全新安装win11 25H2，根本没有卸载补丁一说。
