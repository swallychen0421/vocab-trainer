# 单词训练营 — 高考词汇版

> 基于艾宾浩斯遗忘曲线的背单词 H5 应用，适合上海高中生备考高考英语。

**在线访问**：https://swallychen0421.github.io/vocab-trainer/

---

## 部署说明

### 部署到 GitHub Pages（推荐，数据持久化）

本应用使用 **localStorage** 存储学习数据，每个用户的数据独立保存在自己的浏览器中，**换设备需要手动导出/导入进度**。

**优点**：
- ✅ 完全免费
- ✅ 部署后数据不丢失（存在浏览器本地）
- ✅ 无限次重新部署
- ✅ 国内访问速度快（可绑定自定义域名）

**部署步骤**：

1. **Fork 仓库**
   - 访问 https://github.com/swallychen0421/vocab-trainer
   - 点击右上角 **Fork** 克隆到你的账户

2. **开启 GitHub Pages**
   - 进入你的 Fork 仓库 → **Settings** → 左侧 **Pages**
   - Source 选择 **Deploy from a branch**
   - Branch 选择 **main** / **(root)**
   - 点击 **Save**

3. **等待部署**（约 1-2 分钟）
   - 访问 `https://<你的用户名>.github.io/vocab-trainer/`

4. **（可选）绑定自定义域名**
   - 在 Pages 设置中添加你的域名
   - 按指引在 DNS 添加 CNAME 记录

---

### 手动部署（本地打包）

```bash
# 克隆仓库
git clone https://github.com/swallychen0421/vocab-trainer.git
cd vocab-trainer

# 安装 gh-pages（如果你有自己的域名）
npm install -g gh-pages

# 部署到 gh-pages 分支
npm run deploy
```

---

## 数据迁移

如果你之前使用的是 Render 版本，数据存在 SQLite 中会随部署丢失。请在新版本中：

1. 在旧版本中点击 **设置 → 导出进度**，下载 JSON 文件
2. 在 GitHub Pages 新版中点击 **设置 → 导入进度**，上传该文件

---

## 功能特性

- 📚 20+ 高考高频词汇（含真题例句、词频标注、常考搭配、易错提示）
- 🔄 艾宾浩斯遗忘曲线复习（2→4→7→15→30天间隔）
- 📝 错词本自动收集
- 📅 打卡日历与连续天数统计
- 🔊 TTS 英文发音
- 📤 数据导出/导入（换设备必备）
