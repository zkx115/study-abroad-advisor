# 核心代码示例

> 以下是从项目中提取的关键代码片段，展示核心架构和设计思路。
> 完整可运行代码见项目源码。

---

## 1. 后端 API：选校推荐路由 (server.py)

```python
"""
POST /api/advisor — 选校推荐 API
接收学生档案 JSON，返回 7 维评分 + 四档分层推荐
"""

import json
import os
import uuid
from flask import Flask, request, jsonify

from agents.admission_advisor import AdmissionAdvisor
from agents.supervisor import Supervisor

app = Flask(__name__)
WORKSPACE = os.path.join(os.path.dirname(__file__), "workspace")

# 初始化 Agent（单例，整个服务生命周期复用）
advisor = AdmissionAdvisor(WORKSPACE)
supervisor = Supervisor(WORKSPACE)


@app.route("/api/advisor", methods=["POST"])
def api_advisor():
    """
    选校推荐 API

    Request Body（示例）:
    {
      "student_id": "s_kx",
      "gpa": 3.2,
      "language": {"type": "IELTS", "score": 7.0},
      "gre": null,
      "budget": {"total_usd": 150000},
      "safety_preference": "high",
      "climate_preference": "temperate",
      "career_goal": "stay_abroad",
      "visa_friendly_required": true,
      "completed_prerequisites": [
        "Calculus I-II", "Linear Algebra", "Probability & Statistics",
        "Programming (Python)", "Database Systems"
      ],
      "soft_background": {
        "research": ["Quantum ML for Financial Time Series"],
        "work_experience": ["Co-founder of E-commerce Startup", "Accounting Internship"]
      }
    }

    Response:
    {
      "student_id": "s_kx",
      "advisor": {
        "status": "success",
        "data": {
          "recommendations": [
            {
              "university": "MIT",
              "major": "Financial Engineering",
              "match_score": 8.2,
              "feasibility_level": "match",
              "cost_breakdown": {...},
              "requirements": {...},
              "prerequisite_match_detail": {...},
              "weaknesses": [...],
              "improvement_suggestions": [...]
            }
          ],
          "pareto_frontier": [...],
          "budget_warning": null
        }
      },
      "audit": {
        "data": {"compliance_score": 98, "rollback_required": false}
      }
    }
    """
    try:
        # 1. 解析请求
        student_data = request.get_json()
        if not student_data:
            return jsonify({"status": "error", "error": "No data provided"}), 400

        # 2. 生成/使用 student_id，保存档案
        student_id = student_data.get("student_id", f"web_{uuid.uuid4().hex[:8]}")
        student_data["student_id"] = student_id

        profile_path = os.path.join(
            WORKSPACE, "student_profiles", f"{student_id}.json"
        )
        os.makedirs(os.path.dirname(profile_path), exist_ok=True)
        with open(profile_path, "w", encoding="utf-8") as f:
            json.dump(student_data, f, indent=2, ensure_ascii=False)

        # 3. 运行核心选校逻辑
        advisor_result = advisor.run(student_id)

        # 4. 合规审计（质量把关）
        audit_result = supervisor.audit(
            advisor_result, "AdmissionAdvisor", student_data
        )

        # 5. 返回结果
        return jsonify({
            "student_id": student_id,
            "advisor": advisor_result,
            "audit": audit_result,
        })

    except Exception as e:
        return jsonify({"status": "error", "error": str(e)}), 500


# ─── 启动服务 ─────────────────────────────────────────

if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))
    print(f"留学选校助手启动: http://localhost:{port}")
    app.run(host="0.0.0.0", port=port, debug=True)
```

---

## 2. 核心评分引擎：7 维评分 + 四档分层 (admission_advisor.py 简化版)

```python
"""
AdmissionAdvisor — 选校推荐核心引擎（简化版）

完整版约 900 行，包含：
- 6 维硬约束过滤（预算/安全/GPA/语言/排名/黑名单）
- 7 维评分 + 动态权重 + 自定义权重
- 先修课智能匹配（关键词严格匹配 + Coursera 补课链接）
- 3 阶段多样化选择 + 帕累托前沿
- 竞争度惩罚（录取率越低，惩罚越大）
"""

import json
import os
from typing import List, Dict, Any


class AdmissionAdvisor:
    """选校推荐 Agent"""

    # 默认评分权重（可被学生自定义和 career_goal 覆盖）
    DEFAULT_WEIGHTS = {
        "gpa": 0.28,
        "language": 0.17,
        "gre": 0.12,
        "background": 0.15,
        "prerequisite": 0.15,
        "extra": 0.06,
        "competitiveness": 0.07,
    }

    def __init__(self, workspace_path: str):
        self.workspace = workspace_path

    def run(self, student_id: str) -> dict:
        """
        主流程：加载学生 → 加载院校 → 过滤 → 评分 → 分层 → 输出
        """
        # 1. 加载学生档案
        student = self._load_student(student_id)

        # 2. 加载院校数据库（149 条记录）
        programs = self._load_programs()

        # 3. 硬约束过滤（预算/安全/GPA/排名/语言/排除列表）
        filtered = self._filter_programs(student, programs)

        # 4. 获取动态权重（学生自定义 + career_goal 自适应）
        weights = self._get_weights(student)

        # 5. 7 维评分 + 四档分层
        recommendations = self._score_and_classify(student, filtered, weights)

        # 6. 多样化选择（确保不同国家/分层都有覆盖）
        selected = self._select_diverse(recommendations)

        # 7. 帕累托前沿分析
        pareto = self._pareto_frontier(selected)

        # 8. 预算警告
        budget_warning = self._check_budget(student, selected)

        return {
            "status": "success",
            "data": {
                "recommendations": selected,
                "pareto_frontier": pareto,
                "budget_warning": budget_warning,
            }
        }

    def _score_and_classify(
        self, student: dict, programs: List[dict], weights: dict
    ) -> List[dict]:
        """
        对每个 program 进行 7 维评分，并分为四档：
        - safety (保底): ≥ 9.0
        - match (匹配): ≥ 6.0
        - reach (冲刺): ≥ 4.0
        - lottery (彩票): < 4.0
        """
        results = []

        for p in programs:
            # ── 7 维评分 ──
            gpa_score = self._normalize_gpa(student["gpa"], p)
            lang_score = self._normalize_language(student["language"], p)
            gre_score = self._normalize_gre(student.get("gre"), p)
            bg_score = self._score_background(student.get("soft_background", {}))
            prereq_score = self._normalize_prerequisites(
                student.get("completed_prerequisites", []), p
            )
            extra_score = self._normalize_extra(student, p)
            comp_score = self._normalize_competitiveness(p)

            # 加权求和
            match_score = (
                weights["gpa"] * gpa_score
                + weights["language"] * lang_score
                + weights["gre"] * gre_score
                + weights["background"] * bg_score
                + weights["prerequisite"] * prereq_score
                + weights["extra"] * extra_score
                + weights["competitiveness"] * comp_score
            )

            # ── 四档分层 ──
            if match_score >= 9.0:
                level = "safety"
            elif match_score >= 6.0:
                level = "match"
            elif match_score >= 4.0:
                level = "reach"
            else:
                level = "lottery"

            # ── 构建推荐条目 ──
            recommendation = self._build_recommendation(
                student, p, match_score, level
            )
            results.append(recommendation)

        # 按分数降序排列
        results.sort(key=lambda x: x["match_score"], reverse=True)
        return results

    def _normalize_gpa(self, student_gpa: float, program: dict) -> float:
        """
        GPA 归一化：学生 GPA / 学校建议 GPA × 10，上限 10

        例如：学生 3.2，学校建议 3.7 → 3.2/3.7 × 10 = 8.6
        """
        recommended = float(program.get("min_gpa", 3.0))
        if recommended <= 0:
            return 10.0
        score = (student_gpa / recommended) * 10
        return min(score, 10.0)

    def _normalize_competitiveness(self, program: dict) -> float:
        """
        竞争度惩罚：录取率越低，竞争分越低

        | 录取率   | 竞争分 | 含义     |
        |---------|--------|---------|
        | ≤3%     | 2.0    | 极端竞争 |
        | 3-5%    | 3.5    | 超级竞争 |
        | 5-10%   | 5.0    | 高度竞争 |
        | 10-15%  | 6.5    | 中等竞争 |
        | 15-20%  | 7.5    | 较低竞争 |
        | 20-30%  | 8.5    | 低竞争   |
        | 30-45%  | 9.5    | 很安全   |
        | >45%    | 10.0   | 几乎稳录 |
        """
        admit_rate = float(program.get("admit_rate", 50))

        thresholds = [
            (3, 2.0), (5, 3.5), (10, 5.0), (15, 6.5),
            (20, 7.5), (30, 8.5), (45, 9.5),
        ]
        for threshold, score in thresholds:
            if admit_rate <= threshold:
                return score
        return 10.0

    def _build_recommendation(
        self, student: dict, program: dict, score: float, level: str
    ) -> dict:
        """构建单条推荐（20+ 字段）"""
        return {
            "university": program["university"],
            "major": program["major"],
            "country": program["country"],
            "city": program.get("city", ""),
            "match_score": round(score, 1),
            "feasibility_level": level,
            "cost_breakdown": {
                "tuition_per_year": int(program.get("tuition_usd", 0)),
                "living_per_year": int(program.get("living_cost_usd", 0)),
                "total_2years": (
                    int(program.get("tuition_usd", 0))
                    + int(program.get("living_cost_usd", 0))
                ) * 2,
            },
            "requirements": {
                "recommended_gpa": float(program.get("min_gpa", 0)),
                "min_ielts": float(program.get("min_language_ielts", 0)),
                "min_toefl": int(program.get("min_language_toefl", 0)),
                "gre_required": program.get("require_gre", "optional"),
            },
            "admit_rate": float(program.get("admit_rate", 0)),
            "competitiveness_score": self._normalize_competitiveness(program),
            "safety_score": float(program.get("safety_score", 0)),
            "program_url": program.get("program_url", ""),
        }

    # 以下方法在完整源码中实现（此处省略具体逻辑）─────────

    def _load_student(self, student_id: str) -> dict:
        """从 workspace/student_profiles/{id}.json 加载学生档案"""
        path = os.path.join(self.workspace, "student_profiles", f"{student_id}.json")
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)

    def _load_programs(self) -> List[dict]:
        """从 workspace/university_db/programs.csv 加载院校数据库"""
        import csv
        path = os.path.join(self.workspace, "university_db", "programs.csv")
        with open(path, "r", encoding="utf-8") as f:
            return list(csv.DictReader(f))

    def _filter_programs(self, student: dict, programs: List[dict]) -> List[dict]:
        """6 维硬约束过滤"""
        # 预算 / 安全 / GPA / 排名 / 排除列表 / 语言
        # 完整实现见 admission_advisor.py
        return programs  # 简化版跳过过滤

    def _get_weights(self, student: dict) -> dict:
        """动态权重：默认 + 学生自定义 + career_goal 自适应"""
        return self.DEFAULT_WEIGHTS.copy()

    def _normalize_language(self, lang: dict, program: dict) -> float:
        return 10.0

    def _normalize_gre(self, gre: int, program: dict) -> float:
        return 2.5  # 无 GRE 默认 2.5

    def _score_background(self, background: dict) -> float:
        research = len(background.get("research", []))
        work = len(background.get("work_experience", []))
        return min(5.0 + research * 0.8 + work * 0.6, 10.0)

    def _normalize_prerequisites(self, completed: List[str], program: dict) -> float:
        return 10.0

    def _normalize_extra(self, student: dict, program: dict) -> float:
        return 8.0

    def _select_diverse(self, recs: List[dict]) -> List[dict]:
        return recs[:10]

    def _pareto_frontier(self, recs: List[dict]) -> List[dict]:
        return []

    def _check_budget(self, student: dict, recs: List[dict]):
        return None
```

---

## 3. LLM 调用示例：软背景智能评估

```python
"""
LLM 辅助软背景评分 — 基于学生简历/CV 的深度评估

使用方式：
  1. 在 .env 中配置 LLM_API_KEY
  2. 系统会自动在评分时调用此方法（如果 API 可用）
  3. 如果 API 不可用，回退到规则评分

评分策略：LLM 评分 × 0.3 + 规则评分 × 0.7
"""

def _llm_eval_background(self, student_profile: dict) -> float:
    """
    使用 LLM 评估学生的软背景竞争力

    Args:
        student_profile: 包含 soft_background.research 和 work_experience

    Returns:
        0-10 的背景评分
    """
    research = student_profile.get("soft_background", {}).get("research", [])
    work = student_profile.get("soft_background", {}).get("work_experience", [])
    gpa = student_profile.get("gpa", 0)
    target_major = "CS / Data Science / Financial Engineering"

    # ── 构建 Prompt ──
    system_prompt = """你是一位资深的研究生招生顾问。
请根据学生的研究经历和工作经验，评估其在 {target_major} 方向申请的软背景竞争力。
给出 0-10 的评分，并简要说明原因。

评分标准：
- 0-3: 几乎没有相关经历
- 4-6: 有基础经历，但深度不足
- 7-8: 有扎实的研究或工作经历
- 9-10: 顶会论文 / 顶级公司实习 / 显著成果

只返回 JSON 格式：{"score": 8.5, "reason": "..."}"""

    user_prompt = f"""
学生背景：
- GPA: {gpa}/4.0
- 目标专业方向: {target_major}
- 研究经历:
{chr(10).join(f'  - {r}' for r in research) if research else '  (无)'}
- 工作/实习经历:
{chr(10).join(f'  - {w}' for w in work) if work else '  (无)'}

请评估软背景竞争力。"""

    # ── 调用 LLM ──
    llm_response = self._llm_call(
        prompt=user_prompt,
        system_prompt=system_prompt,
    )

    # ── 解析结果 ──
    try:
        import json as json_module
        result = json_module.loads(llm_response)
        llm_score = float(result.get("score", 5.0))
        return min(max(llm_score, 0), 10)  # 钳制到 0-10
    except (json_module.JSONDecodeError, ValueError, KeyError):
        # LLM 返回格式异常，回退到规则评分
        self.log(f"LLM background eval failed, falling back to rule-based")
        return None  # 调用方会用规则评分
```

---

## 4. 前端：选校卡片组件（Jinja2 模板片段）

```html
<!-- templates/index.html — 选校推荐表格片段 -->

<!--
  17 列表格展示推荐结果：
  层级 | 院校 | 专业 | 匹配分 | 录取率 | 学费/年 | 生活费/年 |
  总花费 | 城市 | 安全 | GPA要求 | 语言要求 | GRE | 先修课 | 补课链接 | 官网 | 反馈
-->

<div class="results-table">
  <table id="results-table">
    <thead>
      <tr>
        <th>层级</th>
        <th>院校</th>
        <th>专业</th>
        <th>匹配分</th>
        <th>录取率</th>
        <th>学费/年</th>
        <th>生活费/年</th>
        <th>总花费(2年)</th>
        <th>城市</th>
        <th>安全</th>
        <th>建议GPA</th>
        <th>语言要求</th>
        <th>GRE</th>
        <th>先修课</th>
        <th>补课</th>
        <th>官网</th>
        <th>反馈</th>
      </tr>
    </thead>
    <tbody id="results-body">
      <!-- 由 JS 动态填充 -->
    </tbody>
  </table>
</div>

<script>
// ── 渲染推荐结果 ──
function renderResults(recommendations) {
  const tbody = document.getElementById('results-body');
  tbody.innerHTML = '';

  const levelBadges = {
    safety:  '<span class="badge badge-green">保底</span>',
    match:   '<span class="badge badge-blue">匹配</span>',
    reach:   '<span class="badge badge-orange">冲刺</span>',
    lottery: '<span class="badge badge-red">彩票</span>',
  };

  const prereqBadges = {
    satisfied:   '<span class="badge badge-green">✓ 满足</span>',
    conditional: '<span class="badge badge-yellow">△ 需补修</span>',
    insufficient:'<span class="badge badge-red">✗ 缺口大</span>',
  };

  recommendations.forEach(r => {
    const row = document.createElement('tr');

    row.innerHTML = `
      <td>${levelBadges[r.feasibility_level] || r.feasibility_level}</td>
      <td><strong>${r.university}</strong></td>
      <td>${r.major}</td>
      <td><strong>${r.match_score}</strong></td>
      <td>${r.admit_rate}%</td>
      <td>$${(r.cost_breakdown.tuition_per_year / 1000).toFixed(0)}k</td>
      <td>$${(r.cost_breakdown.living_per_year / 1000).toFixed(0)}k</td>
      <td>$${(r.cost_breakdown.total_2years / 1000).toFixed(0)}k</td>
      <td>${r.city || '-'}</td>
      <td>${r.safety_score || '-'}</td>
      <td>${r.requirements.recommended_gpa || '-'}</td>
      <td>IELTS ${r.requirements.min_ielts || '-'}</td>
      <td>${r.requirements.gre_required || '-'}</td>
      <td>${prereqBadges[r.prerequisite_status] || '-'}</td>
      <td>
        ${r.prerequisite_match_detail?.remediation?.length
          ? `<a href="${r.prerequisite_match_detail.remediation[0].url}"
               target="_blank" class="course-link">补课 →</a>`
          : '-'}
      </td>
      <td>
        <a href="${r.program_url}" target="_blank" class="program-link">🔗</a>
      </td>
      <td>
        <button onclick="sendFeedback('${r.university}', '${r.major}', 'up')"
                class="feedback-btn">👍</button>
        <button onclick="sendFeedback('${r.university}', '${r.major}', 'down')"
                class="feedback-btn">👎</button>
      </td>
    `;

    tbody.appendChild(row);
  });
}

// ── 提交用户反馈 ──
async function sendFeedback(university, major, feedback) {
  const resp = await fetch('/api/feedback', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({
      student_id: currentStudentId,
      university: university,
      major: major,
      feedback: feedback,
    }),
  });
  const result = await resp.json();
  console.log('反馈已记录:', result);
}

// ── 提交选校请求 ──
async function submitAdvisor() {
  const formData = {
    student_id: 'web_' + Date.now(),
    gpa: parseFloat(document.getElementById('gpa').value),
    language: {
      type: document.getElementById('lang-type').value,
      score: parseFloat(document.getElementById('lang-score').value),
    },
    gre: parseInt(document.getElementById('gre').value) || null,
    budget: {
      total_usd: parseInt(document.getElementById('budget').value),
    },
    safety_preference: document.getElementById('safety').value,
    climate_preference: document.getElementById('climate').value,
    career_goal: document.getElementById('career').value,
    visa_friendly_required: document.getElementById('visa').checked,
    completed_prerequisites: getSelectedPrerequisites(),
    soft_background: {
      research: getResearchItems(),
      work_experience: getWorkItems(),
    },
  };

  const resp = await fetch('/api/advisor', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify(formData),
  });

  const result = await resp.json();

  if (result.advisor?.status === 'success') {
    currentStudentId = result.student_id;
    renderResults(result.advisor.data.recommendations);

    // 显示审计结果
    const auditScore = result.audit?.data?.compliance_score;
    document.getElementById('audit-badge').textContent =
      `合规: ${auditScore}/100 ${auditScore >= 70 ? '✓ 通过' : '✗ 需修正'}`;
  } else {
    alert('选校失败: ' + (result.advisor?.error || '未知错误'));
  }
}
</script>
```
