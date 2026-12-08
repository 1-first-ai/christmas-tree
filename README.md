# 圣诞树 · 互动版（v17.6）

一棵可以旋转、点灯、许愿、放照片的圣诞树，纯静态页面，手机和电脑都能打开。

## 内容

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全部页面逻辑与样式（单文件） |
| `photos/p1-p8.jpg` | 树上的 8 张照片素材 |
| `music.mp3` | 背景音乐 |
| `vendor/` | 手势识别用的 MediaPipe 本地模型（不联网也能跑） |

## 本地预览

摄像头和手势功能要求 `https` 或 `localhost`，不要直接双击打开 html，用本地服务器：

```bash
python -m http.server 8080
```

然后访问 http://localhost:8080

## 在线访问

GitHub Pages：`https://<你的用户名>.github.io/christmas-tree/`

## 说明

- 全部使用相对路径，可放到任意静态托管（GitHub Pages / Netlify / Vercel / 对象存储）。
- `vendor` 目录较大（约 22MB），只服务于手势识别；不需要手势可以整体删掉，其余功能不受影响。