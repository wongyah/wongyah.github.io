---
title: 只给AI看不给我看，微软20万星MarkItDown在搞人类歧视？
excerpt: MarkItDown 会牺牲质量换速度，转换出来的 Markdown 不求完美、能用就行，结构复杂的页面、表格和多栏内容尤其容易糊。
header: 
  teaser: https://pic1.zhimg.com/v2-0b18580225d8dc92e58b024d5e2ebec4_720w.jpg
  overlay_image: https://pic1.zhimg.com/v2-0b18580225d8dc92e58b024d5e2ebec4_720w.jpg
  overlay_filter: 0.5
tags: 内容管理
---

上个月，@技术写作研习社 连发两篇文章种草[微软高赞的开源工具 MarkItDown][article-1]。

刚好，我正想着怎么才能将一些博客文章批量导入腾讯 ima 知识库，以便快速查阅。ima 支持单次添加 10 个网页链接，手动复制网址，解析速度也比较慢。

如果把网页批量下载下来，再转成 Markdown，可以直接上传整个文件夹。需要时，还可以转存为笔记。或许，可以试下 MarkItDown？可是，它为什么只适合 AI 看？

本文将与其他工具一起，对比说明 MarkItDown 的主要功能、应用场景和使用方法，希望能加深普通读者对 MarkItDown 的了解。

## 主要功能

[MarkItDown](https://github.com/microsoft/markitdown) 是微软在 2024 年开源的一个 Python 包和命令行工具，已收获将近 20 万颗星。

它的主要功能是**从各种格式的文件中提取文本**，与文本提取工具 [textact](https://github.com/deanmalmgren/textract) 类似。唯一的区别是，textact 只提取文本，而 MarkItDown 可以将原文件中的一些基础格式转换成 Markdown，比如标题、列表、简单表格和链接等。

![截图：MarkItDown官方简介](https://pic2.zhimg.com/v2-38337279de4eb93515c93996882ee183_1440w.jpg){:standalone style="max-width: 600px;"}

## 应用场景

你可能会问，那 MarkItDown 支持的格式比素有“瑞士军刀”之称的 [Pandoc](https://pandoc.org/) 多吗？单论数量的话，还真没有 Pandoc 多：

Pandoc 最新版目前支持 51 种输入格式、76 种输出格式，外加一个可以自定义的占位格式（输入输出各一个）。

MarkItDown 最新版目前支持大约 20 种输入格式，一种输出格式（即 Markdown）。另外，还支持接入微软 Azure 的文本提取云服务（文档智能和内容理解）以及通过插件自定义输入格式。

> 文档智能 (Document Intelligence) 和内容理解 (Content Understanding) 是微软企业级 AI 平台 [Microsoft Foundry](https://azure.microsoft.com/zh-cn/products/ai-foundry/) 中的两个工具。现在，文档智能已并入内容理解，成为内容理解的一个子工具。

但这俩工具支持的格式不是一波儿的：

Pandoc 支持的格式**以标记语言为主**（比如 Markdown、DocBook 和 XML 等），旨在转换出与原文件结构一致的文件（即双向精确转换），以便进一步编辑、排版或发布。不知道你注意过没有，Pandoc 支持的输入格式里没有 PDF！

MarkItDown 支持的格式**以“AI 不友好”的格式为主**（比如 PDF、Office 三件套、图片和音频等），旨在快速提取文本并保留文件的基本结构，以便喂给 AI 或者文本分析工具。

说得更直白一点，MarkItDown 会牺牲质量换速度，转换出来的 Markdown **不求完美、能用就行**，结构复杂的页面、表格和多栏内容尤其容易糊。所以，它转换出来的内容可以凑合给 AI 看，但你可能看了会头疼。

如果希望获得高质量的内容提取，可以接入微软 Azure 的文本提取云服务（文档智能或内容理解）。也就是说，**想免费就别嫌乱，真嫌乱就掏钱**。

微软一直都是这么现实，也不怪 Obsidian 现任 CEO 在社交平台直接对着微软贴脸开大：如果微软能提供一个质量高的官方库，将 Office 三件套等专有格式转换为 Markdown，那才真有价值！现在的 MarkItDown 就是一个又大又乱的项目！

![截图：Obsidian CEO 的推文](https://pica.zhimg.com/v2-08e7005dca95d5d4208ac89294655186_1440w.jpg){:standalone style="max-width: 600px;"}

怎么说呢，对于有很多历史文档的企业来说，可能多多少少都有一些 “AI 不友好” 的文件。如果全部整理成规范的结构化文档或结构化数据，成本太高转换不起。又急于上线 AI 应用的话，那就试试 MarkItDown 吧！

据我所知，有的传统车企虽然也是结构化写作，但并没有为网页版车主手册专门开发样式表，而是抽取 PDF 手册的样式直接用于网页版。对于 AI、搜索引擎和残障人士，可都不友好。

![截图：某车企的车主手册](https://pic3.zhimg.com/v2-d6ab86e8964ffca5b648c595e9a5b9e8_1440w.jpg){:standalone style="max-width: 800px;"}

## 使用方法

使用 MarkItDown 的方式有三种，不是必须使用 Python 脚本或命令行工具。

如果只是想试一试效果或者只是定期转换几个小文件，可以使用**第三方部署的 MarkItDown 云服务**，比如 [`markitdown.tech`](https://markitdown.tech/)。

![截图：MarkItDown第三方云服务首页](https://pic2.zhimg.com/v2-dd2f08ec2c2356d6ef8f1ec5ac135689_1440w.jpg){:standalone style="max-width: 600px;"}

如果需要转换的文件数量比较多，可以使用**第三方开发的 MarkItDown 桌面应用**。GitHub 和微软应用商店都有（不只一款），微软必应搜索“MarkItDown Desktop”即可。

![截图：MarkItDown桌面应用首页](https://picx.zhimg.com/v2-dddac7306b300b32538cfccc35f12c47_1440w.jpg){:standalone style="max-width: 600px;"}

如果要接入 AI 工作流或 RAG 管道，或者单纯习惯使用命令行或 Python，可以使用 pip 安装或者从源码库安装 **Python 包**。安装前，请确认是否已安装 3.10-3.14 版 Python，并推荐在虚拟环境中安装 MarkItDown。详见 [MarkItDown 的 GitHub 存储库](https://github.com/microsoft/markitdown)。

## 支持的格式

如上文提到的，MarkItDown 目前支持大约 20 种输入格式，大体上分为四类：

| 文件类型 | 支持的格式                                                                     |
|:---------|:-------------------------------------------------------------------------------|
| 办公文档 | PDF、Word (docx)、Excel (xlsx 和 xls)、PPT (pptx)、Outlook 邮件、ZIP 压缩包 和 EPUB |
| 多媒体   | 图片、音频和 YouTube 视频（的网址）                                               |
| 在线内容 | RSS 订阅、维基百科页面、交互式笔记 (Jupyter Notebook) 和必应搜索结果页           |
| 其他     | HTML、CSV 和基于纯文本的格式（txt、Markdown、JSON 和以 `text/` 开头的 MIME 类型）   |

## 参考资料 {#refs}
{:.no_toc}

1. MarkItDown Tech. [How to Convert Any Document to Markdown: 7 Easy Ways in 2026](https://markitdown.tech/blog/convert-any-document-to-markdown). \[2026-11-24]\[2026-11-28].
2. MarkItDown Tech. [MarkItDown vs Pandoc vs Docling (2026): Honest Comparison](https://markitdown.tech/blog/markitdown-vs-pandoc-vs-docling). \[2026-11-24]\[2026-11-28].
3. [Obsidian CEO 在 2024 年发的贴子](https://dragonscave.space/@miki/113656897004920179). \[2024-12-14]\[2026-11-28].
{:.small}

<!-- links -->
[article-1]: https://mp.weixin.qq.com/s/EmdBnm57DOmiIt8G0k0BtQ
