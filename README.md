# 豆绎村韵试用 Demo

# GitHub Release 发布说明

这个目录是“豆绎村韵”浏览器试用 Demo。它是静态网页，不依赖微信开发者工具、后端服务或 Supabase。

## 推荐 Release 资产

发布到 GitHub Release 时，建议上传以下压缩包：

- `douyi-cunyun-trial-demo-v1.0.0.zip`：完整演示包，包含 AR/视频展示素材。
- `douyi-cunyun-trial-demo-v1.0.0-lite.zip`：轻量演示包，不包含 mp4 视频素材，适合快速下载。

## 本地打包

在仓库根目录运行：

```powershell
powershell -ExecutionPolicy Bypass -File scripts/package-trial-demo-release.ps1 -Version v1.0.0
powershell -ExecutionPolicy Bypass -File scripts/package-trial-demo-release.ps1 -Version v1.0.0 -Lite
```

生成文件会放在：

```text
release/
```

## 用户如何运行

用户下载并解压 zip 后，双击：

```text
start-demo-windows.bat
```

如果电脑装有 Python，会自动启动本地服务并打开：

```text
http://127.0.0.1:5177/
```

如果没有 Python，会直接打开 `index.html`。

## 自动 GitHub Release

仓库包含 `.github/workflows/release-trial-demo.yml` 后，推送 `trial-demo-v*` tag 即可自动创建 Release。

```bash
git tag trial-demo-v1.0.0
git push origin trial-demo-v1.0.0
```

GitHub Actions 会自动生成完整包和轻量包，并上传到 GitHub Release。


## Release 下载

请在右侧 Releases 中下载 douyi-cunyun-trial-demo-v1.0.0-lite.zip 或完整版 douyi-cunyun-trial-demo-v1.0.0.zip，解压后双击 index.html 或 start-demo-windows.bat 运行。