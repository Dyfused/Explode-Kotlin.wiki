# 安装与使用 Explode-Kotlin

## 0. 准备工作

在安装前，你需要下载并安装（配置环境）如下程序：

- JDK 或 JRE 8+
- MongoDB v5.0+
- Git *（如果你需要从 EDTA 仓库里拉取官方谱的话）*

## 1. 启动后端服务器

除了服务器管理客户端（composer-client）以外都是控制台程序，所以需要在控制台中运行。为了启动方便，你可以创建如下文件，放置在 `graphql-server-xxx.jar` 相同目录下，类似于 Minecraft 服务器。

```
java -jar graphql-server-xxx.jar
```

## 2. 从 dynamite-charts-repository 仓库导入官谱

完成搭建后端后可以使用 `Ctrl+C` 来终止程序，然后进行数据导入工作。

首先使用 Git 将文件拉（pull）到本地，使用如下指令。因为文件足足有 8 GB，所以需要较长时间的等待。

```
git clone https://github.com/EDTA-gif/dynamite-charts-repository.git
```

完成后应该可以看到目录下多了一个 `dynamite-charts-repository` 的文件夹，然后进行数据导入。

将 `rena-xxx.jar` 放在 `graphql-server-xxx.jar` 相同目录下，执行如下指令。

```
java -jar rena-xxx.jar dynamite-charts-repository/rena_index_list -ig -m
```

等待程序运行完成，即可。你将在目录里看到 `.explode_data` 文件夹。

*记得重新启动服务器。*

## N. 数据迁移

数据迁移需要将 MongoDB 中的数据和 `.explode_data` 的资源一起迁移。否则会导致 ID 对不上造成的资源丢失。

## N. 手动导入商店预览图

在 `.explode_data/store_preview/` 中添加 `<曲谱ID>.jpg` 的图片文件，要求是 JPEG 格式，并且大小为 `480x270`。

## N. 手动导入用户头像

在 `.explode_data/avatar/` 中添加 `<用户ID>.jpg` 的图片文件，要求是 JPEG 格式，并且大小为 `256x256`。*注意是用户ID，不是名称！*

## N. 使用
<!-- TODO：把修改 global-meta 的教程贴在这里 -->
你需要使用工具将客户端的后端和资源服务器改为你的服务器的地址，包含协议（schema）和端口（port）。

例如我的服务器 IP 绑定到了域名 `explode.taskeren.cn` 上，后端默认使用 `10443` 端口，则我们需要把如下字段修改。

| 原字段内容 | 修改后字段内容 |
| :-: | :-: |
| https://api.tunergames.com:10443 | http://explode.taskeren.cn:10443 |
| https://dynamite.tunergames.com | http://explode.taskren.cn:10443 |
