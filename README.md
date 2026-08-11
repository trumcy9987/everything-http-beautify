# Everything HTTP Beautify

为 [Everything](https://www.voidtools.com/) 文件搜索工具打造的现代化 Web 界面，让文件搜索和浏览更美观、更便捷。

## 功能特性

- **关键词搜索** — 支持 Everything 全语法，空格多关键词、`!` 排除、`dm:` 日期筛选等
- **文件夹浏览** — 点击文件夹进入浏览模式，支持返回上级目录
- **网格/列表双视图** — 一键切换，适配不同浏览习惯
- **图片/视频预览** — 内置灯箱查看器，支持图片和视频在线预览，视频懒加载优化性能
- **多选批量下载** — 多选文件后依次下载，无需压缩打包
- **右键菜单** — 复制路径、下载、在文件夹中显示、新标签页打开
- **筛选分类** — 按全部/图片/视频/文件夹/文件快速筛选
- **排序切换** — 支持按文件名、修改日期、大小、路径排序
- **低饱和度配色** — 浅蓝 + 金色点缀，视觉舒适不刺眼

## 截图

### 主界面

![主界面截图](screenshot.png)

### 搜索结果浏览

![视频浏览截图](screenshot-video.png)

## 安装方式

### 前置要求

1. 安装 [Everything](https://www.voidtools.com/downloads/)（推荐 1.5 版本）
2. 安装 Everything [HTTP Server 插件](https://www.voidtools.com/forum/viewtopic.php?t=11648)

### 步骤

1. **启用 HTTP 服务器**
   - 打开 Everything → 工具 → 选项 → HTTP 服务器
   - 勾选"启用 HTTP 服务器"
   - 端口默认 80（如被占用可改为其他端口，如 90）
   - 点击确定

2. **放置文件**
   - 找到 Everything 的 HTTP Server 目录（通常位于 `C:\Users\用户名\AppData\Roaming\Everything\HTTP Server\`）
   - 将 `index.html` 和 `search-proxy.html` 放入该目录

3. **访问页面**
   - 本机访问：打开浏览器输入 `http://localhost`（改了端口则加端口号，如 `http://localhost:90`）
   - 局域网内其他设备访问：`http://你的电脑IP`（如 `http://192.168.1.100`）

### 文件说明

| 文件 | 作用 |
|------|------|
| `index.html` | 主页面，包含完整的搜索界面和交互逻辑 |
| `search-proxy.html` | **必需**。通过 iframe postMessage 代理搜索请求，绕过浏览器跨域限制 |

> 两个文件必须放在同一目录下，缺一不可。

## 搜索语法

| 语法 | 说明 | 示例 |
|------|------|------|
| 空格 | 同时匹配多个关键词 | `扬子 指导视频` |
| `!` | 排除关键词 | `大犀 !原素材` |
| `dm:` | 按日期筛选 | `dm:2026` / `dm:202601-202612` |
| `path:` | 搜索指定路径 | `path:"D:\视频"` |

更多语法参考Everything-帮助-搜索语法

## 许可

MIT License
