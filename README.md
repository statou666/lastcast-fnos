# Lastcast for fnOS（飞牛）

飞牛 fnOS 应用包，基于 [Lastcast](https://github.com/statou666/lastcast) 的 Docker **完整版**镜像
（`ghcr.io/statou666/lastcast:latest`，内置 ffmpeg + yt-dlp）。

## 结构

```
lastcast-fnos/
├── manifest                     # 应用包元信息（appname/version/port 等）
├── ICON.PNG / ICON_256.PNG      # 应用中心图标
├── config/
│   ├── privilege                # 以独立包用户运行（非 root）
│   └── resource                 # 声明 Docker Compose 项目
├── cmd/main                     # start/stop/status（status 检查容器）
├── app/
│   ├── docker/docker-compose.yaml  # 使用完整版镜像，映射 ${TRIM_SERVICE_PORT}:8563
│   └── ui/
│       ├── config               # 桌面入口（iframe，端口 8563）
│       └── images/icon_*.png    # 入口图标
```

## 说明

- `platform=all`：镜像为 linux/amd64 + linux/arm64 多架构。
- 数据持久化使用命名卷 `lastcast-data` 挂载到容器 `/data`。
- 服务端口 `8563`，`checkport=true` 由系统在启动前检测占用。
- 应用自带登录鉴权；如暴露公网请自行加反向代理/HTTPS。

## 打包与上架

```bash
# 本地调试包（不签名）
fnpack build --nosign

# 正式上架需先配置开发者证书后签名打包
fnpack build
```

然后在飞牛开发者中心创建应用、上传 `.fpk`、提交审核。详见
[飞牛应用开放平台](https://developer.fnnas.com/docs/guide/)。