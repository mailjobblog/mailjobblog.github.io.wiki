## 引言

对于初始化完成的 hexo 网站项目，你可以采用以下方式对网站进行简单的管理，例如：发布新文章，文章图片添加。

## 方法介绍

### 文章发布

在我们放置博客文件的文件夹Hexo中 `source/_posts/` 目录下存放着所有博文的Markdown文件，初始化只有一个 `hello-world.md` 文件。
我们可以在 Git Bash 中创建新博文：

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

### 博文中插入图片

可以把图片统一放置在source/images目录下，然后在使用时用下述方式引用。

```
![img](/images/image.jpg)
```

更多相关的操作，可以查看Hexo的[官网](https://hexo.io/zh-cn/docs/writing)。

