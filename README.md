# 🎓 留学申请智能选校助手 (Study Abroad Advisor)

> 一个基于多 Agent 架构的研究生选校推荐系统。输入你的背景（GPA / 语言成绩 / 预算 / 先修课），自动输出 7 维评分 + 四档分层的院校推荐。

**当前状态：⚠️ WIP (Work In Progress) — 本地可运行，持续迭代中**

---

## 💡 为什么做这个项目

我在准备留学申请时发现：**手工筛选 39 所院校 × 12 个专业，逐一查阅官网核对 GPA/语言/先修课要求，是一件极其耗时且容易遗漏的事。**

与其花几十个小时做机械的信息收集，不如写一个工具来自动化这个过程——这就是这个项目的起点。（由于作者最近有些事情，先做个初稿上传）

---

## ✨ 功能列表

- [x] **7 维评分模型**：GPA 匹配度 / 语言成绩 / GRE / 软背景 / 先修课匹配 / 偏好适配 / 竞争度修正
- [x] **四档分层**：保底 (≥9.0) → 匹配 (≥6.0) → 冲刺 (≥4.0) → 彩票 (<4.0)
- [x] **先修课智能匹配**：自动对比已修课程 vs 学校要求，缺失课程自动推荐 Coursera 补课链接
- [x] **39 所院校数据库**：覆盖美国 / 英国 / 加拿大 / 澳大利亚 / 新加坡 / 香港等 11 个地区，149 条专业记录
- [x] **成绩单自动解析**：上传 PDF / Excel 成绩单 → 自动提取课程名和分数（支持中英文课程名映射）
- [x] **Web 可视化界面**：17 列表格展示 + 4 标签页（硬性条件 / 偏好 / 软背景 / 自定义权重）
- [x] **用户反馈收集**：每行推荐支持 👍👎 反馈
- [x] **合规审计 Agent**：自动检查输出质量，得分 < 70 触发回滚
- [ ] **LLM 深度集成**：计划用 LLM 评估软背景 + 生成个性化选校理由（架构已预留 API 接口）
- [ ] **真实录取数据**：当前院校数据为模拟数据（seed=42），计划对接真实录取数据库
- [ ] **截止日期管理**：计划加入申请轮次 (Round 1/2/3) 和截止日期倒计时

---

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| **后端** | Python 3.10+ / Flask |
| **数据存储** | SQLite / CSV / JSON |
| **前端** | Jinja2 模板 + 原生 HTML/CSS/JS |
| **测试** | pytest (28 个测试用例) |
| **数据处理** | Pandas / pdfplumber / openpyxl |
| **数据校验** | JSON Schema (jsonschema) |
| **LLM 接口** | OpenAI API / Ollama（架构已预留，功能开发中）|

---

## 🚀 本地运行

### 环境要求

- Python 3.10+
- pip

### 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/zkx115/study-abroad-advisor.git
cd study-abroad-advisor

# 2. 安装依赖
pip install -r requirements.txt

# 3. （可选）配置 LLM API
cp .env.example .env
# 编辑 .env，填入你的 API Key
# LLM_API_KEY=sk-xxx
# LLM_BASE_URL=https://api.openai.com/v1
# LLM_MODEL=gpt-4o

# 4. 生成院校数据（首次运行）
python -m data.generate_programs

# 5. 启动 Web 服务
python server.py
# 访问 http://localhost:5000
```

### CLI 模式

```bash
# 先生成一个测试学生
python -m data.generate_students --count 1

# 运行选校推荐
python main.py run advisor --student-id s_kx

# 运行全流程（选校 + 规划 + 追踪）
python main.py pipeline --student-id s_kx --yes

# 运行测试
python main.py test

# 生成评估报告
python main.py eval advisor
```

---

## 📁 目录结构

```
study-abroad-advisor/
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
├── main.py                      # CLI 入口（argparse）
├── server.py                    # Flask Web Server（9 个 API 端点）
├── storage.py                   # SQLite 存储后端
├── eval_report.py               # 评估报告生成器
│
├── agents/                      # 多 Agent 系统
│   ├── base_agent.py            # Agent 基类（文件 IO / JSON Schema 校验 / LLM 接口）
│   ├── admission_advisor.py     # ★ 核心选校 Agent（7 维评分 + 四档分层）
│   ├── application_manager.py   # 申请规划 Agent（时间线 + 材料清单）
│   ├── admission_tracker.py     # 录取追踪 Agent（状态流转 + 补申建议）
│   ├── supervisor.py            # 审计 Agent（合规检查 + 质量评分）
│   └── orchestrator.py          # 编排器（Agent 协作 + 反馈闭环）
│
├── schemas/                     # JSON Schema 定义
│   ├── advisor_output.json
│   ├── manager_output.json
│   ├── tracker_output.json
│   └── supervisor_output.json
│
├── data/                        # 数据生成
│   ├── generate_programs.py     # 院校数据库生成（39 校 × 12 专业）
│   └── generate_students.py     # 虚拟学生生成（50 个测试样本）
│
├── utils/
│   └── transcript_parser.py     # 成绩单解析（PDF/Excel → 课程 + GPA）
│
├── workspace/                   # 运行时数据（.gitignore 排除）
│   ├── student_profiles/        # 学生档案 JSON
│   ├── university_db/           # 院校数据库 CSV
│   ├── agent_outputs/           # Agent 输出归档
│   ├── feedback/                # 用户反馈
│   ├── rules.json               # 合规规则
│   └── master_log.json          # 全流程日志
│
├── tests/                       # 测试（28 个用例）
│   ├── test_admission_advisor.py
│   ├── test_application_manager.py
│   ├── test_admission_tracker.py
│   └── test_supervisor.py
│
└── templates/
    └── index.html               # Web 前端（17 列表格 + 4 标签页）
```

---

## 📊 评分公式

```
match_score = 0.28 × gpa_norm           # GPA vs 学校建议均分
            + 0.17 × lang_norm          # 语言成绩 vs 学校门槛
            + 0.12 × gre_norm           # GRE 成绩
            + 0.15 × bg_score           # 软背景（研究 + 实习）
            + 0.15 × prereq_norm        # 先修课匹配度
            + 0.06 × extra_norm         # 安全 + 气候 + 签证
            + 0.07 × comp_norm          # 竞争度惩罚（录取率越低，惩罚越大）
```

权重支持自定义（Web 界面滑块调整），也可根据 `career_goal` 自动适配（如"留美工作"→ 签证权重翻倍）。

---

## 🔧 API 端点

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/advisor` | 提交学生档案 → 返回推荐列表 + 审计报告 |
| POST | `/api/pipeline` | 全流程（Advisor + Manager + Tracker）|
| POST | `/api/feedback` | 用户反馈 👍👎 |
| POST | `/api/parse/transcript` | 上传成绩单 PDF/Excel → 提取课程 + GPA |
| POST | `/api/import/programs` | 批量导入院校数据 CSV/JSON |
| GET | `/api/status/<id>` | 查询学生状态 |
| POST | `/api/advisor/prereq-table` | 生成先修课对比 HTML 表格 |
| GET/POST | `/api/config/llm` | LLM API 配置 |

---

## 📝 待完成功能

- [ ] 对接真实院校录取数据库（替代模拟数据）
- [ ] LLM 深度集成（软背景智能评估 + 选校理由生成）
- [ ] 申请截止日期管理 + 倒计时
- [ ] 前端重构为 React/Vue SPA
- [ ] Docker 容器化部署
- [ ] 多用户支持 + 认证
- [ ] 国际化（英文界面）

---

## 🖼️ 截图

> *截图占位 — 待补充*

```
┌─────────────────────────────────────────────────┐
│                                                 │
│          [Web 界面截图 — 17 列推荐表格]           │
│                                                 │
│          [先修课详情表截图]                       │
│                                                 │
│          [权重滑块截图]                           │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

## 📄 许可

MIT License

---

## 🙋‍♂️ 作者

**邹凯璇 (KX)** · 

- GitHub: [@zkx115](https://github.com/zkx115)
