# 猫咪哈气 · Old_Wu_java 服务端资源包

**简体中文** | [English](./README.en.md)

给 **Minecraft Java 版 1.21.6** 的服务器换一群红眼猫。玩家进服加载资源包后，猫会发出老吴的语音和哈气声，生气和爱心粒子也随之改变。

[下载资源包 ZIP](https://github.com/st-cx/oldwu-serverpack/releases/download/v1.0.0/old_wu_java_serverpack.zip) · [查看 v1.0.0 发布说明](https://github.com/st-cx/oldwu-serverpack/releases/tag/v1.0.0)

## 服主配置

1. 打开服务器的 `server.properties`，找到下面两个配置项。已有同名项时，替换原值前先备份旧配置。
2. 将两行一起复制进去。下载地址和 SHA-1 校验值对应同一个 **v1.0.0** 压缩包。

```properties
resource-pack=https://github.com/st-cx/oldwu-serverpack/releases/download/v1.0.0/old_wu_java_serverpack.zip
resource-pack-sha1=9ffab50f18b942f886463f3b2ae41d3ca980d5a0
```

保存文件并重启服务器。用 1.21.6 客户端重新进服，允许加载服务器资源包，找一只猫检查外观和声音。

如果你自行托管并重新打包了 ZIP，请同时更新地址和校验值。需要恢复原来的资源包时，换回备份的两项配置并重启。

## 替换内容

| 原版资源 | 加载后的效果 |
| --- | --- |
| 全部 12 种猫的皮肤 | 红眼愤怒猫 |
| 猫的哈气、受伤、死亡、呼噜和日常叫声 | 老吴语音与哈气声 |
| 生气粒子和爱心粒子 | 分别替换为 `maomao` 和 `recovery` |

粒子纹理是游戏共用资源，其他用到这两种粒子的场景也可能显示新效果。
