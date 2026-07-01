# 装修获客AI工作台

这是一个可直接静态部署的单页版测试站点，当前目标是先尽快上线验证访问、演示和内部测试，不引入后端、数据库、登录或真实 AI 接口。

## 当前结构

- `index.html`：主页面，包含页面结构、样式和脚本，可直接双击在浏览器打开
- `assets/`：预留给后续图片、CSS、JS 等静态资源

当前版本资源已经内联在 `index.html` 中，因此部署时只需要上传这个目录即可。

## 本地打开

1. 直接双击 `index.html`
2. 或者用 Chrome / Edge 打开

说明：

- 当前数据保存在浏览器本地存储中
- 不依赖本地绝对路径
- 不依赖 Node.js、数据库或服务器接口

## GitHub 上传步骤

1. 在 GitHub 新建一个空仓库，例如：`decoration-ai-workbench`
2. 在本地项目目录执行：

```bash
git init
git add .
git commit -m "chore: prepare static site for deployment"
git branch -M main
git remote add origin <你的 GitHub 仓库地址>
git push -u origin main
```

如果当前电脑已经登录 GitHub，推送会直接成功；如果提示登录、授权或验证码，按提示完成即可。

## Vercel 部署步骤

### 方式一：从 GitHub 导入

1. 打开 Vercel
2. 选择 `Add New Project`
3. 导入这个 GitHub 仓库
4. Framework Preset 选择 `Other`
5. Build Command 留空
6. Output Directory 留空
7. 点击 Deploy

### 方式二：直接拖拽部署

1. 打开 Vercel
2. 进入新建项目页面
3. 直接把当前项目文件夹拖进去
4. 等待部署完成

## 注意事项

- 这是静态测试版，适合先上线验证访问和演示流程
- 数据默认保存在访问者自己的浏览器里，换浏览器或清缓存会丢失
- 后续如果要接真实 AI、账号体系或云端存储，再单独升级架构
