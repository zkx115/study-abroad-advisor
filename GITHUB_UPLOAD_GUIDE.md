# GitHub 上传与持续更新指南

> 即使代码不完美，也可以先上传一个基础版本。README 写清楚 **WIP (Work In Progress)**，面试官反而欣赏持续迭代的习惯。

---

## 第一步：初始化本地 Git 仓库

```bash
# 进入项目目录
cd study-abroad-assistant/

# 初始化 Git（如果还没有）
git init

# 添加所有文件（.gitignore 会自动排除敏感数据）
git add .

# 首次提交
git commit -m "🎉 init: 留学申请智能选校助手 v0.1

- 7 维评分 + 四档分层推荐
- 39 所院校 × 149 条专业数据库
- 成绩单自动解析（PDF/Excel）
- 28 个 pytest 测试用例
- Web 界面 + CLI 双模式
- 状态：WIP，本地可运行，持续迭代中"
```

---

## 第二步：创建 GitHub 仓库并推送

### 方式 A：先在 GitHub 创建仓库（推荐）

1. 打开 https://github.com/new
2. Repository name: `study-abroad-advisor`
3. Description: `🎓 AI-powered graduate school recommendation system | 7-dimension scoring, multi-agent architecture`
4. **不要勾选** "Add a README file"（本地已有）
5. 创建后复制远程地址

```bash
# 添加远程仓库
git remote add origin https://github.com/zkx115/study-abroad-advisor.git

# 推送
git branch -M main
git push -u origin main
```

### 方式 B：用 gh CLI

```bash
# 安装 GitHub CLI: winget install GitHub.cli
gh auth login
gh repo create study-abroad-advisor --public --source=. --push
```

---

## 第三步：保持持续更新

### 推荐的分支策略（单人项目简化版）

```bash
# main 分支：始终保持可运行状态
# 开发在 feature 分支进行

# 开始新功能
git checkout -b feature/real-admission-data
# ... 写代码 ...
git add .
git commit -m "feat: 对接真实录取数据库 API"
git push -u origin feature/real-admission-data

# 完成后合并回 main
git checkout main
git merge feature/real-admission-data
git push
```

### Commit 信息规范（推荐 Conventional Commits）

| 前缀 | 用途 | 示例 |
|------|------|------|
| `feat:` | 新功能 | `feat: 添加 LLM 背景评估模块` |
| `fix:` | 修 bug | `fix: GPA 过滤阈值修正` |
| `docs:` | 文档 | `docs: 更新 README 截图` |
| `refactor:` | 重构 | `refactor: 提取评分引擎到独立模块` |
| `test:` | 测试 | `test: 补充先修课匹配边界用例` |
| `chore:` | 杂项 | `chore: 更新 .gitignore` |

### 推荐的迭代节奏

```
每次坐下来写代码：
1. git pull origin main          # 同步最新代码
2. 开发功能                       # 写码
3. git add . && git commit       # 小步提交
4. git push                      # 推到 GitHub

每周至少 push 一次，让 GitHub 贡献图保持活跃。
面试官会看你的 GitHub 活跃度！
```

---

## 常见问题

**Q: API Key 不小心提交了怎么办？**

```bash
# 1. 立即去 API 提供商后台 revoke 这个 key
# 2. 从 Git 历史中彻底删除
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch .env" \
  --prune-empty --tag-name-filter cat -- --all

# 3. 强制推送（谨慎！）
git push origin --force --all
```

**Q: workspace/ 下的数据要不要上传？**

不要！`.gitignore` 已配置排除。workspace/ 下的学生档案、成绩单等包含个人信息，不应公开。

**Q: 没有 GitHub Student Pack 怎么办？**

去 https://education.github.com/pack 用学校邮箱申请，免费获得 GitHub Copilot、Namecheap 域名、DigitalOcean $200 额度等。
