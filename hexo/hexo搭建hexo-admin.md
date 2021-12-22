---
title: Hexo 搭建 hexo-admin 管理网站
categories: blog
toc: true
abbrlink: 3006805619
date: 2021-01-21 15:00:00
---
<meta name="referrer" content="no-referrer"/>

## 1. 原始方法

在我们放置博客文件的文件夹Hexo中，`source/_posts/` 目录下存放着所有博文的Markdown文件，初始化只有一个 `hello-world.md` 文件。
我们可以在Git Bash中创建新博文：

```
hexo new <title>
```

在_posts目录下会生成相应的.md文件，接下来我们可以编辑该文件，直接写博文啦。（注意使用Markdown语法）
![img](http://img.github.mailjob.net/oss.github/20210218115827.jpeg)

写完博文后，执行即可在博客中更新。

```
hexo g
hexo d
```

如果要删除博文，则直接把_posts目录下相应的.md文件删除，再执行上述命令即可。
PS：关于在博文中插入图片
可以把图片统一放置在source/images目录下，然后在使用时用下述方式引用。

```
![](/images/image.jpg)
```

更多相关的操作，可以查看Hexo的[官网](https://hexo.io/zh-cn/docs/writing)。

## 2. Hexo Admin插件管理

可以看出，用原生的方法来管理博文十分的不便，因此便有了Hexo Admin这一插件来方便我们的操作。
首先，安装插件。

```
npm install --save hexo-admin
```

启动服务器。

```
hexo server -d
```

即可在localhost:4000/admin/中编辑博文了。
![img](http://img.github.mailjob.net/oss.github/20210218115815.jpeg)

![img](http://img.github.mailjob.net/oss.github/20210218115819.jpeg)



然后，Deploy之前，还需要编辑配置文件 `_config.yml`。(否则会出现Error: Config value "admin.deployCommand" not found或者Error: spawn hexo ENOENT之类的报错。)
如果是Windows则在末尾加上

```
# hexo-admin authentification
admin:
  deployCommand: hexo-pubish.bat
```

然后在同级目录新建 `hexo-pubish.bat` 文件，文件内容如下：

```
hexo g -d
```

如果是Linux系统则参考[Issues](https://github.com/jaredly/hexo-admin/issues/70)。
编辑完毕后，就可以点击Deploy，直接部署发布Github博客上。
![img](http://img.github.mailjob.net/oss.github/20210218115741.jpeg)

#### PS：关于Hexo Admin插入图片

Hexo Admin可以直接复制图片粘贴，然后自动下载到 `source/images` 目录并重命名。但在Windows中粘贴后会出现裂图。这时就需要手动把括号中的前后两个斜杠去掉，就能正常显示。

![img](http://img.github.mailjob.net/oss.github/20210218115746.jpeg)

![img](http://img.github.mailjob.net/oss.github/20210218115752.jpeg)