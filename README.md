# 杰哥聊天室 PWA 部署指南

## 文件清单
```
jiegeapp/
├── index.html      # 主页面
├── manifest.json   # PWA 配置
├── sw.js           # 离线缓存
├── icon-192.png    # 小图标
├── icon-512.png    # 大图标
└── README.md       # 本文件
```

## 最快部署方式：Vercel（免费，5分钟）

1. 注册 https://vercel.com（用 GitHub 登录）
2. 点 "Add New Project" → "Upload"
3. 把整个 jiegeapp 文件夹拖进去
4. 点 Deploy
5. 得到一个 https://xxx.vercel.app 的地址
6. 手机打开这个地址，点"添加到主屏幕"就变 App 了

## 其他免费部署选项

### Netlify
1. 去 https://app.netlify.com/drop
2. 拖入文件夹
3. 自动生成地址

### GitHub Pages
1. 创建 GitHub 仓库
2. 上传文件
3. Settings → Pages → 选 main 分支
4. 得到 https://你的用户名.github.io/仓库名

## 粉丝使用方式

### iPhone
打开网址 → Safari 分享按钮 → "添加到主屏幕"

### Android
打开网址 → Chrome 会自动弹出安装提示 → 点"安装"

安装后桌面上会出现"杰哥"图标，打开就是全屏 App 体验。

## 注意事项
- PWA 需要 HTTPS 才能工作（Vercel/Netlify 自动提供）
- 本地双击打开 index.html 可以测试聊天功能，但 PWA 安装功能需要部署后才生效
- API Key 存在用户浏览器本地，不经过你的服务器
