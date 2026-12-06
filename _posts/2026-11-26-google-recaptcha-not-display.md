---
title: 登录或注册时卡在谷歌人机验证（reCAPTCHA），我是这么解决的
excerpt: 其实我早就有这个插件，只是一直没真正弄明白怎么用。我的反射弧有点长……
header: 
  teaser: https://picx.zhimg.com/70/v2-004f5aa433d0c2d6f07950860c1eb339_1440w.jpg
  overlay_image: https://picx.zhimg.com/70/v2-004f5aa433d0c2d6f07950860c1eb339_1440w.jpg
  overlay_filter: 0.5
tags: 行业观察
---

不知道从什么时候开始，我在 Oxygen XML 网站注册的账号不能登录了。年初[试用 Oxygen 内容管理系统][article-1]的时候，我发现也不能使用邮箱创建组织和注册组织成员。

![动图：登录Oxygen XML网站账号被卡](https://picx.zhimg.com/v2-94f248f8f8689b4016b4a7421eec92c9_1440w.gif){:standalone style="max-width: 600px;"}

这两个问题产生的原因其实是一样的：Oxygen 使用了谷歌的人机身份验证技术（即 reCAPTCHA 验证码），而国内用户访问不了谷歌网站。

这个问题并非个例。访问国外的其他网站或应用时，也经常出现这种情况。网上一搜，提问和答案都是一箩筐，但鱼龙混杂、优劣难辨。

这两天，我刚好费了一会儿工夫，把解决方法搞明白了。分享一下，希望能帮到正好遇到相同问题的小伙伴儿，也方便我自己日后随时查询。

## 安装浏览器插件

[Gooreplacer](https://github.com/jiacai2050/gooreplacer) 是在 GitHub 开源的浏览器插件（也叫扩展），可以用来屏蔽或重定向网址 (URL)。

你可以从微软 Edge、谷歌 Chrome 或火狐浏览器的插件市场下载并安装 Gooreplacer。 

![截图：从插件市场安装 Gooreplacer](https://pic2.zhimg.com/v2-b97d01d9f3d29469873471890b7d4bbd_1440w.jpg){:standalone style="max-width: 600px;"}

## 打开插件设置页面

下面以 Edge 浏览器为例说明如何配置重定向规则，其他浏览器同理。

点击浏览器右上角的三点图标（即设置及其他），在弹出的菜单中选择【扩展】>【管理扩展】，打开扩展页面。

![截图：管理扩展的位置](https://picx.zhimg.com/v2-fe9dc9cb7c82dba2c0d882892a32add3_1440w.jpg){:standalone}

在扩展页面，找到 Gooreplacer 插件的卡片。先点击卡片右侧的开关按钮，启用 Gooreplacer。再点击卡片左下角的【详细信息】按钮，打开 Gooreplacer 信息页面。

![截图：Gooreplacer 卡片的位置](https://pic1.zhimg.com/v2-8bcfa549267540c7722cc14957bc89dc_1440w.jpg){:standalone}

在 Gooreplacer 信息页面，下滑到最底部，点击【扩展选项】，打开插件设置页面。

![截图：扩展选项的位置](https://picx.zhimg.com/v2-b5f5ae7c88a823b233a47f4328543169_1440w.jpg){:standalone}

## 配置重定向规则

在插件设置页面，下滑到规则编辑器 (Rule Editor) 区域的末尾，然后点击【编辑】按钮。

![截图：编辑按钮的位置](https://picx.zhimg.com/v2-f5a225e9fb627c28c272f453609fecc3_1440w.jpg){:standalone style="max-width: 650px;"}

将下面的三条规则复制到编辑区：

~~~text
||www.google.com/recaptcha,wildcard,redirect
transform:host=recaptcha.net

||www.google.com/recaptcha/api.js,wildcard,redirect
transform:host=recaptcha.net

||www.google.com/js/bg/*.js,wildcard,redirect
transform:host=google.cn
~~~

前两条规则会将人机验证请求转发到谷歌提供的 reCAPTCHA 备用站点 ([www.recaptcha.net](http://www.recaptcha.net))。第三条规则会将 JavaScript 资源请求转发到谷歌中国站点 ([www.google.cn](http://www.google.cn))。想深入了解规则的写法，请查阅[插件文档](https://liujiacai.net/gooreplacer/rules/)。

粘贴好规则以后，点击【保存】按钮。

## 测试

依次将以下三个网址复制到浏览器中：
[google.com/recaptcha](https://www.google.com/recaptcha)
[google.com/recaptcha/api.js](https://www.google.com/recaptcha/api.js)
[google.com/js/bg/a.js](https://www.google.com/js/bg/a.js)

如果它们分别跳转到以下网站，说明规则生效了：
[recaptcha.net/recaptcha](https://www.recaptcha.net/recaptcha)
[recaptcha.net/recaptcha/api.js](https://www.recaptcha.net/recaptcha/api.js)
[google.cn/js/bg/a.js](https://www.google.cn/js/bg/a.js)

规则生效后，再次登录 Oxygen XML 网站，要么出现错误提示，要么登录成功，不会一直转圈圈了。

![截图：登录 Oxygen XML 的错误提示](https://pic3.zhimg.com/v2-d3f2449f1a1af30770fe9e22b2ab9d6e_1440w.jpg){:standalone style="max-width: 600px;"}

在 Oxygen Content Fusion 中使用邮箱注册账号，界面上会出现人机身份验证复选框。

![截图：人机验证复选框](https://picx.zhimg.com/v2-b720d11aa26af27a4d7c5a0023103167_1440w.jpg){:standalone style="max-width: 600px;"}

欢迎关注**公众号@技术传播百态说**，在后台发送关键字 **读者群**，扫码加入 **技术传播百态说读者群**。这里有一群热情又好奇的职场达人可以和你一起聊技术写作、文档技术、实用工具和职场八卦！

## 参考资料 {#refs}
{:.no_toc}

1. [Gooreplacer Rule Specification](https://liujiacai.net/gooreplacer/rules/). \[未知]\[2026-11-24].
2. 知乎@lbgood114. [解决验证码reCAPTCHA无法加载的问题](https://zhuanlan.zhihu.com/p/697720501). \[2024-05-14]\[2026-11-24].
{:.small}

<!-- links -->
[article-1]: https://mp.weixin.qq.com/s/8vCu0yhH9Q_IDY5lDZl91g "Oxygen Content Fusion初体验：我的文件哪去了?"
