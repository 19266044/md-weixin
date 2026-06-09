# md-weixn

一个适合微信公众号排版的 Markdown 转换器。

它是纯静态工具，打开 `index.html` 就能直接使用，不依赖后端，也不强制要求 Node 环境。

## 功能特点

- 左侧 Markdown 编辑，右侧实时预览
- 支持多种公众号风格配色
- 支持简洁版式和多种布局
- 支持白天 / 夜间 / 跟随时间模式
- 支持字体大小预设和拖拽调节
- 支持阅读字数和预计阅读时长
- 支持表格优化显示
- 支持一键复制富文本内容
- CDN 不可用时自动切换到离线 Markdown 解析

## 文件说明

- [index.html](C:/Users/E/Documents/md-weixn/index.html)
  主程序，直接打开即可使用
- [serve.js](C:/Users/E/Documents/md-weixn/serve.js)
  可选的本地静态服务脚本
- [vercel.json](C:/Users/E/Documents/md-weixn/vercel.json)
  Vercel 静态部署配置
- [netlify.toml](C:/Users/E/Documents/md-weixn/netlify.toml)
  Netlify 静态部署配置
- [.nojekyll](C:/Users/E/Documents/md-weixn/.nojekyll)
  GitHub Pages 兼容标记

## 本地使用

### 方式 1：直接打开

直接双击 [index.html](C:/Users/E/Documents/md-weixn/index.html) 就可以使用。

适合：

- 本地自己用
- 发给别人直接打开
- 不想安装任何环境

### 方式 2：本地起静态服务

如果你更习惯用 `http://` 访问，可以运行：

```bash
node serve.js
```

然后打开：

```text
http://127.0.0.1:4173
```

说明：

- 这个方式需要本机安装 Node.js
- 但这只是可选方案，不是必须

## 是否需要 Node 环境

结论很简单：

- 使用工具：不需要
- 部署到静态平台：通常不需要
- 本地运行 `serve.js`：需要

也就是说，这个项目最核心的使用方式就是直接打开 `HTML`。

## 部署方式

这是一个纯静态项目，所以几乎所有静态托管平台都能直接部署。

### 1. GitHub Pages

适合开源展示和免费托管。

步骤：

1. 把仓库推到 GitHub
2. 打开仓库 `Settings`
3. 进入 `Pages`
4. 在 `Build and deployment` 中选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`
   - `Folder`: `/ (root)`
5. 保存后等待发布

说明：

- 这个仓库已经带了 `.nojekyll`
- 纯静态页面不需要构建命令

### 2. Vercel

适合想快速上线的人。

步骤：

1. 登录 [Vercel](https://vercel.com)
2. 导入这个 GitHub 仓库
3. 直接部署即可

说明：

- 仓库已包含 [vercel.json](C:/Users/E/Documents/md-weixn/vercel.json)
- 不需要填写构建命令
- 不需要输出目录

### 3. Netlify

也很适合静态页面托管。

步骤：

1. 登录 [Netlify](https://www.netlify.com)
2. 新建站点并连接仓库
3. 直接部署

说明：

- 仓库已包含 [netlify.toml](C:/Users/E/Documents/md-weixn/netlify.toml)
- 发布目录已经配置为当前目录

### 4. Cloudflare Pages

步骤：

1. 登录 [Cloudflare Pages](https://pages.cloudflare.com)
2. 连接你的 GitHub 仓库
3. 构建配置填写：
   - Framework preset: `None`
   - Build command: 留空
   - Build output directory: `.`
4. 点击部署

### 5. 其他静态托管

也可以直接部署到这些地方：

- 腾讯云 COS 静态网站
- 阿里云 OSS 静态网站
- AWS S3 静态站点
- 宝塔静态站点
- nginx / Apache 静态目录

本质上只要能托管 `index.html` 就可以。

## Markdown 解析说明

当前采用双保险策略：

- 优先使用在线 `marked` CDN
- 如果 CDN 无法访问，自动切换为内置离线解析器

这样即使网络不好，也能正常使用。

## 开源

推荐直接开源到 GitHub，作为纯静态工具项目维护很轻量。

## License

本项目使用 [MIT License](C:/Users/E/Documents/md-weixn/LICENSE)。
