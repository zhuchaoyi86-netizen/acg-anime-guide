# acgnavi · 动漫追番资料站

[打开网站](https://zhuchaoyi86-netizen.github.io/acg-anime-guide/) · [静态构建脚本](scripts/build-static-site.mjs) · [腾讯云部署说明](docs/tencent-cos-deploy.md)

按题材、年代、类型和评分筛选作品，查看系列观看顺序与平台检索入口。试着输入“海贼”，打开详情，再点收藏。无需注册，收藏不会跨设备同步。

## 更新内容

1. 在 [app.js](app.js) 中维护精选条目与交互，在 [index.html](index.html) 和 [styles.css](styles.css) 中调整布局。
2. 批量更新前先检查 [数据脚本](scripts/fetch-anime-dataset.mjs) 的来源与输出路径。检查生成文件的差异，避免覆盖手工维护的内容。
3. 按下方命令构建并检查搜索、收藏和移动端布局。提交源文件，构建产物由 GitHub Actions 生成。

## 项目结构

- `index.html`：页面结构
- `styles.css`：页面样式
- `app.js`：前端逻辑和精选资料
- `anime-dataset.js`：扩容后的作品库
- `scripts/fetch-anime-dataset.mjs`：生成作品库的脚本
- `assets/`：图片资源
- `assets/posters/`：本地缓存的热门海报
- `assets/lucide.min.js`：本地图标脚本
- `.github/workflows/deploy-pages.yml`：自动发布配置
- `.github/workflows/sync-gitee.yml`：同步到 Gitee 的模板
- `.github/workflows/deploy-tencent-cos.yml`：发布到腾讯云 COS 的模板
- `.github/workflows/deploy-edgeone-pages.yml`：发布到 EdgeOne Pages 的模板
- `scripts/build-static-site.mjs`：生成发布目录 `dist/`
- `edgeone.json`：EdgeOne Pages 构建配置


## 本地构建与检查

使用 Node.js 20 或以上版本，在根目录执行以下命令。构建会重新生成 dist，请将改动保存在源文件中。

```bash
node --check app.js
node scripts/build-static-site.mjs
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

访问 [本地站点](http://127.0.0.1:8000)，搜索作品并切换筛选条件。收藏保存在当前浏览器，禁用存储时仅在当前页面有效。平台链接提供检索入口，实际可观看范围以平台为准。

### 发布渠道

主分支更新会触发 GitHub Pages。Gitee 和腾讯云 COS 为可选渠道。配置对应工作流所需的凭据并核对目标仓库或存储桶后，分别在 Actions 仓库变量中把 `ENABLE_GITEE` 或 `ENABLE_TENCENT_COS` 设为 `true` 才会运行相应任务。请勿将凭据写入源码。

EdgeOne Pages 也为可选渠道。核对工作流中的站点名并配置部署凭据后，将仓库变量 `ENABLE_EDGEONE` 设为 `true`。备用同步不会强制覆盖分叉的 Gitee 分支，也不会自动删除 COS 上的旧文件。
