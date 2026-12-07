# Portfolio — 单页作品集

- 🌐 在线预览：https://kettybluce.github.io/portfolio/
- 💻 源码仓库：https://github.com/kettybluce/portfolio

一个零依赖的单页个人作品集网站，双击 `index.html` 即可在浏览器打开，也能直接托管到 GitHub Pages。

## 改成你自己的信息
用任意编辑器打开 `index.html`，把这些占位替换掉：
- `Your Name` → 你的名字
- `you@example.com` → 你的邮箱
- `https://github.com/yourname` → 你的 GitHub（页内共 3 处项目链接 + 1 处联系按钮）
- `https://www.linkedin.com/in/yourname` → 你的 LinkedIn
- 三个项目卡片里的标题 / 描述 / 标签 / 链接

## 本地预览
直接双击 `index.html`，或在该目录运行一个本地服务：
```bash
python -m http.server 8080
```
然后浏览器打开 http://localhost:8080

## 部署到 GitHub Pages（可选）
仓库 Settings → Pages → Build and deployment → Source 选 `Deploy from a branch`，
分支选 `main`、目录选 `/ (root)`，保存后等一分钟即可通过
`https://<你的用户名>.github.io/<仓库名>/` 访问。
