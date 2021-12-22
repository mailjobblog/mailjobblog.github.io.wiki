## 引言

在 `hexo管理网站方式二` 文章中，介绍了利用 `hexo-admin` 管理网站的方法，但是用过 `hexo-admin` 可能深有体会，就是改插件无论是文章管理上，还是在图片资源的管理上，都比较生硬，很没有现代化的感觉，所以用起来感觉不是很好用。  
所以本文结合作者自己的感受，将会讲一讲作者在网站管理过程中，用起来非常舒适的网站管理组合工具。

## Typora+PicGo介绍

### Typora

Typora是一款免费的轻量级Markdown编辑器，它有 OS X、Windows、Linux 三个平台的版本，界面设计简洁。支持数学公式，流程图等功能。

### PicGo

PicGo 算得上一款比较优秀的图床工具。它是一款用 Electron-vue 开发的软件，可以支持微博，七牛云，腾讯云COS，又拍云，GitHub，阿里云OSS，SM.MS，imgur 等8种常用图床，功能强大，简单易用。

### 管理工具下载

- Markdown创作工具：https://www.typora.io
- PicGo图床：https://github.com/Molunerfinn/picgo/releases
- 截图工具：https://zh.snipaste.com


### PicGo图床配置：

```
设定AccessKey： ***
设定SecretKey：***
设定存储空间名：***
设定访问网址：**
确认存储区域：**
设定网址后缀：
指定存储路径：**/
```

**插件设置里面，打开【时间戳重命名】开关**  

这样命名的资源比较整齐

![](http://img.github.mailjob.net/jefferyjob.github.io/20210204231300.png)

### Typora编辑器配置picgo如下

这样做的话，在 Typora 粘贴的图片资源，可以直接鼠标右键自动上传到COS仓库，是非常方便的 

![](http://img.github.mailjob.net/jefferyjob.github.io/image-20210122020542805.png)