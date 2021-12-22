## Hexo-Admin插件管理

可以看出，用原生的方法来管理博文十分的不便，因此便有了Hexo Admin这一插件来方便我们的操作。
首先，安装插件。

```
npm install --save hexo-admin
```

启动服务器。

```
hexo server -d
```

即可在localhost:4000/admin/中编辑博文了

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