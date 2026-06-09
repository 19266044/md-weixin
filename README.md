# md-weixn

一个适合微信公众号排版的 Markdown 转换器，主打：

- 左侧 Markdown 编辑
- 右侧微信文章风格实时预览
- 多主题、多版式
- 阅读时长提示
- 一键复制带样式富文本
- 纯静态单页，可直接打开 `HTML`

## 特点

- 不依赖后端
- 不要求 Node 才能运行
- 双击 [index.html](C:/Users/E/Documents/md-weixn/index.html) 就能直接用
- 在线优先使用 `marked` CDN 解析 Markdown
- CDN 不可用时自动切换到内置离线解析器

## 文件结构

- [index.html](C:/Users/E/Documents/md-weixn/index.html)
  主页面，包含样式、交互逻辑和离线兜底解析
- [serve.js](C:/Users/E/Documents/md-weixn/serve.js)
  一个可选的本地静态服务脚本
- [LICENSE](C:/Users/E/Documents/md-weixn/LICENSE)
  开源许可证

## 本地使用

### 方式 1：直接打开 HTML

最简单，直接双击 [index.html](C:/Users/E/Documents/md-weixn/index.html) 即可。

适合：

- 自己本地使用
- 临时发给别人使用
- 不想安装任何环境

### 方式 2：本地静态服务

如果你希望通过 `http://` 访问，而不是 `file://`，可以用本项目自带脚本：

```bash
node serve.js
```

然后访问：

```text
http://127.0.0.1:4173
```

说明：

- 这一步需要本机有 Node.js
- 但这只是可选方案，不是运行前提

## 部署方式

这个项目是纯静态页面，所以可以部署到几乎所有静态托管平台。

### 方式 1：GitHub Pages

适合开源展示和免费托管。

步骤：

1. 把仓库推到 GitHub
2. 进入仓库 `Settings`
3. 打开 `Pages`
4. 在 `Build and deployment` 里选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: 选择你的主分支，例如 `main`
   - Folder: `/ (root)`
5. 保存后等待 GitHub 发布

特点：

- 免费
- 适合开源项目主页
- 不需要构建命令

### 方式 2：Vercel

适合想要更快上线、后续也可能继续扩展的人。

步骤：

1. 把仓库推到 GitHub
2. 登录 [Vercel](https://vercel.com)
3. 选择 `Add New Project`
4. 导入这个 GitHub 仓库
5. 因为它是静态项目，通常保持默认即可
   - Framework Preset: `Other`
   - Build Command: 留空
   - Output Directory: 留空
6. 点击部署

特点：

- 很适合静态站
- 配置少
- 后续如果你想改成工程化项目，也方便继续升级

### 方式 3：Netlify

步骤：

1. 把仓库推到 GitHub
2. 登录 [Netlify](https://www.netlify.com)
3. 新建站点并连接仓库
4. 构建配置保持静态站默认即可
   - Build command: 留空
   - Publish directory: `.`
5. 部署

特点：

- 部署静态项目很方便
- 配置简单

### 方式 4：Cloudflare Pages

步骤：

1. 把仓库推到 GitHub
2. 登录 [Cloudflare Pages](https://pages.cloudflare.com)
3. 创建新项目并连接仓库
4. 构建配置填写：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `.`
5. 部署

特点：

- 访问速度通常不错
- 对静态页面很友好

### 方式 5：任意静态空间 / 对象存储

你也可以直接把 [index.html](C:/Users/E/Documents/md-weixn/index.html) 上传到任何支持静态托管的地方，比如：

- OSS 静态网站托管
- COS 静态网站托管
- S3 + 静态站点
- 宝塔静态站点
- nginx / Apache 静态目录

只要能返回这个 HTML 文件即可。

## 是否需要 Node 环境

结论：

- 使用：不需要
- 部署到静态平台：通常不需要
- 本地起 `serve.js`：需要

也就是说，这个项目最核心的运行方式是：

```text
直接打开 HTML 就能用
```

## Markdown 解析说明

当前解析策略是双保险：

- 优先使用 CDN 版 `marked`
- CDN 拿不到时自动切换内置离线解析器

离线解析器已经覆盖常见内容：

- 标题
- 段落
- 列表
- 引用
- 表格
- 行内代码
- 代码块
- 链接
- 分隔线

适合绝大多数公众号内容排版场景。

## 开源建议

如果你准备发到 GitHub，建议仓库说明里强调这几点：

- 这是纯静态工具
- 可直接打开 HTML 使用
- 支持多种静态托管平台
- 内置离线兜底解析

## License

本项目使用 [MIT License](C:/Users/E/Documents/md-weixn/LICENSE)。
