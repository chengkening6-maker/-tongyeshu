# 部署指南

## 🚀 快速部署到 Netlify（推荐）

### 前置条件
- GitHub 账号
- Netlify 账号（可用 GitHub 登录）

### 步骤

#### 1. 创建 GitHub 仓库
```bash
cd C:/Users/Leo/comic-site-v1
git init
git add .
git commit -m "Initial commit: 橙可能个人网站"
git branch -M main
git remote add origin https://github.com/你的用户名/tongyeshu.git
git push -u origin main
```

#### 2. 在 Netlify 部署
1. 访问 https://app.netlify.com/
2. 点击 "Add new site" → "Import an existing project"
3. 选择 "GitHub"
4. 选择你的仓库 `tongyeshu`
5. 保持默认设置：
   - Build command: (留空)
   - Publish directory: `.`
6. 点击 "Deploy site"

#### 3. 自定义域名（可选）
1. 部署完成后，点击 "Domain settings"
2. 点击 "Add custom domain"
3. 输入你的域名（如 `tongyeshu.com`）
4. 按照提示配置 DNS

### ✅ 完成！
你的网站会自动部署到 `https://你的站点名.netlify.app`

---

## 🔷 部署到 Vercel

### 步骤

#### 1. 创建 GitHub 仓库（同上）

#### 2. 在 Vercel 部署
1. 访问 https://vercel.com/
2. 点击 "Add New" → "Project"
3. 选择 "Import Git Repository"
4. 选择你的仓库 `tongyeshu`
5. 保持默认设置
6. 点击 "Deploy"

### ✅ 完成！
你的网站会自动部署到 `https://tongyeshu.vercel.app`

---

## 📄 部署到 GitHub Pages

### 步骤

#### 1. 创建 GitHub 仓库（同上）

#### 2. 启用 GitHub Pages
1. 在 GitHub 仓库页面，点击 "Settings"
2. 左侧菜单点击 "Pages"
3. 在 "Source" 下选择：
   - Branch: `main`
   - Folder: `/ (root)`
4. 点击 "Save"

### ✅ 完成！
你的网站会部署到 `https://你的用户名.github.io/tongyeshu/`

**注意**：GitHub Pages 不支持表单提交，如果需要表单功能请使用 Netlify。

---

## 🔧 部署前检查清单

### 必须完成
- [ ] 修改 `sitemap.xml` 中的域名
- [ ] 修改 `robots.txt` 中的域名
- [ ] 修改所有 HTML 文件中的 Open Graph URL

### 建议完成
- [ ] 准备并上传图片资源（favicon、个人照片、OG 图片）
- [ ] 添加真实的联系方式
- [ ] 测试所有彩蛋功能
- [ ] 在四个频道添加真实内容

### 可选优化
- [ ] 申请自定义域名
- [ ] 配置 HTTPS（Netlify/Vercel 自动提供）
- [ ] 提交网站到 Google Search Console
- [ ] 添加网站统计（Google Analytics / Umami）

---

## 🔄 更新网站

### 自动部署
推送到 GitHub 后，Netlify/Vercel 会自动重新部署：

```bash
git add .
git commit -m "更新内容"
git push
```

### GitHub Pages
推送后需要等待几分钟才能看到更新。

---

## 💡 部署后配置域名

### 在 Netlify 配置
1. 购买域名（推荐：Namecheap, GoDaddy, 阿里云）
2. 在域名提供商处设置 DNS：
   - 类型: `A`，名称: `@`，值: `75.2.60.5`
   - 类型: `CNAME`，名称: `www`，值: `你的站点名.netlify.app`
3. 在 Netlify 添加自定义域名
4. 启用 HTTPS（自动）

### 在 Vercel 配置
1. 购买域名
2. 在 Vercel 项目设置中添加域名
3. 按照提示配置 DNS
4. HTTPS 自动启用

---

## 🆘 常见问题

### Q: 图片不显示？
A: 确保图片文件已上传到 `assets/` 目录并推送到 GitHub。

### Q: 表单提交不工作？
A: 只有 Netlify 支持表单。需要在 Netlify 部署并确保表单有 `data-netlify="true"` 属性。

### Q: 彩蛋功能失效？
A: 检查浏览器控制台是否有 JavaScript 错误。

### Q: 404 错误？
A: 确保所有 HTML 文件都已推送到仓库。

---

需要帮助？查看文档或提交 Issue。
