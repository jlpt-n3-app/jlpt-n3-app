# JLPT N3 毎日学習アプリ

## 📱 手机桌面安装步骤

### 方法一：Vercel 部署（推荐，免费）

**第一步：上传到 GitHub**
1. 注册 GitHub 账号：https://github.com
2. 点击右上角 "+" → "New repository"
3. 仓库名填：`jlpt-n3-app`，选 Public，点 Create
4. 点 "uploading an existing file"
5. 把这个文件夹里的所有文件拖进去上传
6. 点 "Commit changes"

**第二步：部署到 Vercel**
1. 注册 Vercel 账号：https://vercel.com（用 GitHub 账号登录）
2. 点 "Add New Project"
3. 选择刚才创建的 `jlpt-n3-app` 仓库
4. 点 "Deploy"，等待约1分钟
5. 部署完成后会得到一个网址，如：`https://jlpt-n3-app.vercel.app`

**第三步：添加到手机桌面**

iOS（iPhone/iPad）：
1. Safari 打开上面的网址
2. 点底部分享按钮（方块+箭头图标）
3. 向下滑找到「添加到主屏幕」
4. 名称改为「JLPT N3」，点「添加」
5. 桌面上会出现图标，点击全屏打开 ✅

Android：
1. Chrome 打开网址
2. 点右上角三个点菜单
3. 选「添加到主屏幕」或「安装应用」
4. 确认添加 ✅

---

## 项目文件说明

```
jlpt-n3-app/
├── index.html          # 入口页面
├── package.json        # 依赖配置
├── vite.config.js      # 构建配置
├── vercel.json         # 部署配置
├── public/
│   ├── manifest.json   # PWA配置（桌面图标）
│   └── icon.png        # 应用图标
└── src/
    ├── main.jsx        # React入口
    └── App.jsx         # 主应用（全部功能）
```

## 功能
- 📝 每日15个N3单词（翻转卡片）
- ✏️ 语法讲解 + 练习（接续规则+例句双语）
- 📖 读解练习（逐句点击翻译）
- 🎧 听解练习（男女声分角色朗读+双语脚本）
- 🔥 连续打卡记录
- ⏳ 考试倒计时
