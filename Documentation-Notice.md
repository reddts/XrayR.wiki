# 文档说明与 Docker 简要部署

> [!WARNING]
> 旧文档站 [XrayR-doc](https://xrayr-project.github.io/XrayR-doc/) 及其 Docker 安装页面对应早期版本，没有跟随当前代码持续更新。请勿直接照搬旧教程；不同分支或 Release 的配置、安装方式可能不同。

## 当前版本以什么为准

请查看正在使用的分支或 Release，并以对应版本的源码和配置为准：

| 参考内容 | 位置 |
| --- | --- |
| 配置文件示例 | [release/config/config.yml.example](https://github.com/reddts/XrayR/blob/master/release/config/config.yml.example) |
| Docker 构建方式 | [Dockerfile](https://github.com/reddts/XrayR/blob/master/Dockerfile) |
| 发布文件 | [GitHub Releases](https://github.com/reddts/XrayR/releases) |

## Docker 简要部署

以下命令从项目源码构建镜像。请先取得与目标版本对应的源码，在源码目录中执行。

### 1. 准备配置

```sh
cp release/config/config.yml.example config.yml
```

编辑 `config.yml`，填写面板地址、API 密钥、节点信息及所需的证书和其他配置。

### 2. 构建镜像

```sh
docker build -t xrayr:local .
```

### 3. 启动容器

```sh
docker run -d \
  --name XrayR \
  --restart unless-stopped \
  -v "$PWD/config.yml:/etc/XrayR/config.yml:ro" \
  xrayr:local
```

如果配置使用本地证书或其他文件，请把相应目录挂载到配置中填写的容器路径。例如，证书配置指向 `/etc/XrayR/cert/` 时，可添加：

```sh
-v "$PWD/cert:/etc/XrayR/cert:ro"
```

## 部署前检查

- `ApiHost` 必须是容器可访问的地址。配置示例中的 `127.0.0.1` 指向容器自身；面板运行在宿主机时，请改用容器可访问的宿主机地址。
- 使用 Docker bridge 网络时，为配置启用的每个节点端口添加对应的 `-p 主机端口:容器端口` 映射；按实际配置决定需要开放的端口和协议。
- 查看运行日志：`docker logs -f XrayR`。
- 若旧教程与对应版本的源码、配置示例或 Release 文件不一致，以对应版本的项目文件为准。
