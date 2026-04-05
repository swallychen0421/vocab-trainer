# 📚 单词训练营

基于艾宾浩斯遗忘曲线的背单词工具，支持多词库、成就系统、生词记忆强化。

**在线访问**：https://你的用户名.github.io/vocab-trainer/

---

## ✨ 功能特色

- 🧠 **艾宾浩斯记忆法** — 科学安排复习时间，遗忘曲线精准对抗
- 📚 **多词库支持** — 高考 / 四六级 / 考研 / 雅思，可在线加载
- 🏅 **成就系统** — 学习过程中自动解锁勋章，保持动力
- 🔊 **TTS 朗读** — 浏览器原生语音，边听边记
- 📝 **词根词缀分析** — 自动识别词根词缀，构建词汇网络
- 📱 **移动端优化** — 完美适配手机浏览器，随时随地背单词
- 💾 **本地存储** — 进度自动保存，换设备可通过 JSON 导入导出
- 🌊 **H5 版本** — 无需审核，立即可用，任何人都能访问

---

## 🚀 快速部署（GitHub Pages 免费托管）

### 方式一：一键Fork（推荐，30秒完成）

1. 点击本仓库右上角 **Fork** → 创建你的仓库
2. 进入你的仓库 → **Settings** → **Pages**
3. Source 选择 **Deploy from a branch**，Branch 选择 `gh-pages` / `/ (root)`
4. 保存后等待 1-2 分钟，访问 `https://你的用户名.github.io/vocab-trainer/`

### 方式二：从头创建

```bash
# 1. 创建新仓库
git init
git add .
git commit -m "feat: 单词训练营 H5"

# 2. 推送到 GitHub
git remote add origin https://github.com/你的用户名/vocab-trainer.git
git push -u origin main

# 3. GitHub Actions 自动部署（上面已配置好）
# 访问 https://github.com/你的用户名/vocab-trainer/settings/pages
# 启用 Pages，Source 选择 GitHub Actions
```

---

## 📖 使用指南

### 首次使用
1. 选择你的**词库**（高考/四六级/考研/雅思）
2. 设定每日**新词目标**（建议 15-25 词/天）
3. 开始学习！

### 每日学习
- **学新词**：按设定的每日目标学习新单词
- **复习**：根据艾宾浩斯曲线，系统自动安排需要复习的单词
- **全部**：混合新词和复习

### 记忆强化
- 选择「忘了」或「模糊」时，自动弹出**场景造句 + 记忆提示**
- 包含词根词缀分析、联想记忆、真实例句

### 数据管理
- 进度自动保存在浏览器本地（localStorage）
- 支持**导出 JSON**备份 / **导入 JSON**恢复
- 换设备时导出自定义 JSON 文件，新设备导入即可

---

## 🎯 艾宾浩斯复习原理

| 你的选择 | 下次复习时间 |
|---------|------------|
| 😕 忘了 | 退一阶，尽快复习 |
| 😰 模糊 | 1 天后 |
| 😊 记得 | 2 → 4 → 7 → 15 → 30 天 |
| 🌟 很熟 | ✅ 标记为已掌握 |

---

## 📁 文件结构

```
vocab-trainer/
├── index.html          # 完整单页应用（HTML+CSS+JS）
├── README.md           # 本文件
└── .github/
    └── workflows/
        └── deploy.yml  # GitHub Pages 自动部署脚本
```

---

## 🌐 自定义词库（可选）

如需使用自己的词库，准备如下 JSON 文件：

```json
[
  {
    "name": "hello",
    "usphone": "həˈloʊ",
    "ukphone": "həˈləʊ",
    "trans": ["int. 你好"]
  }
]
```

在设置页导入，或修改代码中的 `VOCAB_SOURCES` 配置添加新词库 URL。

---

## 📄 License

MIT — 可自由使用、修改、部署。
"# vocab-trainer" 
"# vocab-trainer" 
