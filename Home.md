# BiliNote Wiki

[BiliNote](https://github.com/zhangcnafu/BiliNote) 是一个 AI 视频笔记生成工具：贴入 B 站、YouTube、抖音或快手链接，自动下载、转写，再用大模型生成结构化的 Markdown 笔记。

这个 Wiki 收录**源码版**的使用说明。原始文档在仓库的 [`docs/`](https://github.com/zhangcnafu/BiliNote/tree/master/docs) 目录，Wiki 页面由该目录同步而来。

## 页面

| 页面 | 内容 |
| --- | --- |
| [[源码版使用说明]] | 桌面开发版、源码网页版、抖音生成笔记、本机配置 |
| [[运行时文件存放位置]] | `runtime-paths.json` 的默认目录布局与修改方法 |

## 启动脚本

脚本放在仓库的 `docs/scripts/` 里，不随 Wiki 分发，点下面的链接查看或下载：

- [start-desktop-dev.cmd](https://github.com/zhangcnafu/BiliNote/blob/master/docs/scripts/start-desktop-dev.cmd)：启动「BiliNote · 源码开发版」（Tauri 桌面开发版）
- [start-web.cmd](https://github.com/zhangcnafu/BiliNote/blob/master/docs/scripts/start-web.cmd)：启动源码网页版，浏览器访问 <http://127.0.0.1:8484/>
- [stop-backend.cmd](https://github.com/zhangcnafu/BiliNote/blob/master/docs/scripts/stop-backend.cmd)：停止 8484 上的共享后端
- [_load-runtime.cmd](https://github.com/zhangcnafu/BiliNote/blob/master/docs/scripts/_load-runtime.cmd)：被上面几个脚本调用，读取 `runtime-paths.json` 里的 Python 环境路径

## 阅读顺序

1. 先看 [[源码版使用说明]]，确认自己用桌面开发版还是源码网页版；
2. 数据（模型、笔记、日志）存在哪、怎么改位置，看 [[运行时文件存放位置]]。

---

文档随仓库 `master` 分支更新；若 Wiki 与仓库 `docs/` 不一致，以仓库为准。
