---
title: Hexo 图片上传七牛云
categories: blog
toc: true
abbrlink: 3930982599
date: 2021-01-21 15:00:00
---
<meta name="referrer" content="no-referrer"/>

# 相关链接

> 插件github地址：https://github.com/gyk001/hexo-qiniu-sync
>
> 七牛云注册：https://www.qiniu.com/



# 开始安装



### 安装七牛云插件

- 安装七牛云插件

  ```dart
  npm install hexo-qiniu-sync --save
  ```

### 配置相关信息

- 配置站点文件**_config.yml**，配置入内容（**注意**：添加到配置文件时，把//去掉）

```csharp
#plugins:
# - hexo-qiniu-sync

qiniu:
  offline: false
  sync: true
  bucket: blogwenbo
  //这里将其注释掉，不注释，执行hexo g报错
  # secret_file: sec/qn.json or C:
  access_key: your access_key
  secret_key: your secret_key
  // 上传的资源子目录前缀.如设置，需与urlPrefix同步
  dirPrefix: static
  //外链前缀
  urlPrefix: http://p2zukkwm9.bkt.clouddn.com/static
  //使用默认配置即可
  up_host: http://upload.qiniu.com
  //本地目录
  local_dir: static
  // 是否更新已经上传过的文件(仅文件大小不同或在上次上传后进行更新的才会重新上传)
  update_exist: true
  image: 
    folder: images
    extend: 
  js:
    folder: js
  css:
    folder: css
```

- 生成七牛配置路径，执行下面命令任意一个

```
hexo s
或
hexo g

//终端输出
INFO  -----------------------------------------------------------
INFO  qiniu state: online
INFO  qiniu sync:  true
INFO  qiniu local dir:  static
INFO  qiniu url:   http://blogwenbo.com/static
INFO  -----------------------------------------------------------
INFO  Start processing
INFO  Now start qiniu sync.
INFO  Need upload file num: 0
```

就会在**static**目录下生成**images**、**css**、**js**三个文件夹。这时我们把测试图片**七牛云.png**放在**images**文件夹下，然后按照如下标签语法书写：

```
{% qnimg 七牛云.png title:七牛云 alt:七牛云 'class:' extend:?imageView2/2/w/450 %}
```

![img](http://img.github.mailjob.net/oss.github/20210218115154.webp)

- 同步静态资源到七牛云空间，主要有两种方式，一种是使用hexo命令，还有一种是使用七牛插件命令，可以参考GitHub文档：[hexo-qiniu-sync](https://link.jianshu.com/?t=https%3A%2F%2Fgithub.com%2Fgyk001%2Fhexo-qiniu-sync)

```dart
//1、启用本地服务器.即使用 hexo server 命令（简写为 hexo s）
//当以本地服务器模式启动后，会自动监测 local_dir 目录下的文件变化， 会自动将新文件进行上传。
如果文件进行了修改，但设置中没有启用 update_exist 配置，则不会更新到七牛空间。
hexo s
hexo server

//2、使用命令行命令(sync | s | sync2 | s2)
//命令行命令会扫描 local_dir 目录下的文件，同步至七牛空间。
hexo qiniu sync
hexo qiniu s
hexo qiniu sync2
hexo qiniu s2
```

### 问题解决

- 没有注释**secret_file: sec/qn.json or C:**报错

  只需要吧这个注释掉就行了

  ```bash
  # secret_file: sec/qn.json or C:
  ```

- [hexo-qiniu-sync安装好后，hexo s命令不见了，hexo d也提示问题 #41](https://github.com/gyk001/hexo-qiniu-sync/issues/41)

  ```csharp
  //将其注释就好了
  #plugins:
  # - hexo-qiniu-sync
  ```

