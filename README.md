[README.md](https://github.com/user-attachments/files/36275557/README.md)
# mc360
Minecraft 基岩版 360 全景工具
# MC360 全景

Minecraft 基岩版（1.16.221）球面全景工具：按固定朝向拍 26 张截图，拼成 360°×180° 等距柱状全景（写 GPano 元数据，相册里能当 photo sphere 看）。

## 文件

| 文件 | 说明 | 大小 |
|---|---|---|
| `MC360.apk` | 安卓端合成 App（`com.doubao.mc360`，v1.6，minSdk 29） | 57 KB |
| `MC360Pano.mcpack` | 基岩版行为包（v2.0.0），负责 26 格自动站位 | 5 KB |

## 安装

**App**：下载 `MC360.apk`，允许安装未知来源，直接安装。纯 Java 零依赖，无任何权限，自签名。

**行为包**：下载 `MC360Pano.mcpack`，用文件管理器点开，选「用 Minecraft 打开」。进世界后在「行为包」里启用，不需要实验性玩法开关，但需要允许作弊。

## 行为包用法

```
① 站定别动，输 /function mc360/start，按截图
② 输 /function mc360/next 按截图，重复 25 次
③ 拍完进 MC360 App，切「上传·批量」→「按顺序多选导入」
```

拍错输 `/function mc360/reset` 重来。其它：`mc360/check` 查进度，`mc360/env` 固定光照，`mc360/restore` 交还光照。

拍摄要求：视野 60.40°、屏幕动画与视角摇晃关闭、HUD 隐藏，全程站定不动。

## 校验

```
bdb7468e2a7d4d86814aea3325ce44f02200a0b691cd07ace2721fe44c12bc49  MC360.apk
a5a784f07df1afc13f82a892eee58a2af82c2f1665b22e878b510369cb50a967  MC360Pano.mcpack
```

## 实现要点

- 只做球面重投影与拼接，不补画、不生成内容、不做上采样，颜色逐通道不变
- 亮度均衡只在相邻图之间用统一系数，保持色相
- 极点按实测俯仰回拉（天顶 1.14°、天底 0.95°），跨排接缝柔化
- 输出完整球面，宽高严格 2:1，2960×1848 素材落 9000×4500
