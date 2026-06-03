# 部署建议

> 当前项目为本地开发阶段，以下为几种推荐的部署方案。

---

## 方案对比

| 方案 | 适合场景 | 费用 | 复杂度 |
|------|---------|------|--------|
| **Railway** | 快速部署，零配置 | 免费额度可用 | ⭐ 低 |
| **Render** | Flask 后端 + 静态前端 | 免费额度可用 | ⭐ 低 |
| **Vercel + Railway** | 前端 Vercel，后端 Railway | 免费 | ⭐⭐ 中 |
| **Docker + 云服务器** | 完全自主可控 | ~$5/月 | ⭐⭐⭐ 高 |

---

## 方案 1：Railway（推荐，最简单）

[Railway](https://railway.app) 支持直接从 GitHub 仓库部署 Python 应用。

### 步骤

1. **注册 Railway** → 用 GitHub 账号登录
2. **New Project** → "Deploy from GitHub repo" → 选择你的仓库
3. Railway 会自动检测 `requirements.txt` 和 Python 项目
4. **设置启动命令**：
   ```
   python server.py
   ```
5. **设置环境变量**（Settings → Variables）：
   ```
   PORT=5000
   LLM_API_KEY=sk-xxx（可选）
   ```
6. **生成域名** → Railway 自动分配 `xxx.up.railway.app`

### 注意事项

- Railway 免费额度每月 $5，足够个人项目使用
- 每次 `git push` 到 main 分支会自动重新部署
- 需要在根目录添加 `Procfile`（可选，Railway 会自动检测）：
  ```
  web: python server.py
  ```

---

## 方案 2：Render

[Render](https://render.com) 提供免费的 Web Service。

### 步骤

1. **New Web Service** → 连接 GitHub 仓库
2. **配置**：
   - **Runtime**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python server.py`
3. **环境变量**：同上
4. Render 会分配 `xxx.onrender.com` 域名

### 注意事项

- 免费实例在 15 分钟无访问后会休眠，首次访问可能需要 30 秒唤醒
- 可以使用 [UptimeRobot](https://uptimerobot.com) 定时 ping 防止休眠

---

## 方案 3：Vercel（前端） + Railway（后端）

如果未来将前端重构为 React/Vue SPA：

- **前端**：部署到 Vercel（免费，自动 CI/CD）
- **后端 API**：部署到 Railway/Render
- 前端通过环境变量 `VITE_API_URL` 指向后端地址

---

## 方案 4：Docker 自部署

```dockerfile
# Dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# 生成院校数据
RUN python -m data.generate_programs

EXPOSE 5000

CMD ["python", "server.py"]
```

```bash
# 构建并运行
docker build -t study-abroad-advisor .
docker run -p 5000:5000 --env-file .env study-abroad-advisor
```

可部署到：
- [Fly.io](https://fly.io)（免费额度）
- [DigitalOcean App Platform](https://www.digitalocean.com/products/app-platform)
- 阿里云 / 腾讯云轻量服务器

---

## 推荐路线

```
当前阶段（本地开发）
    ↓
1. 先上传 GitHub（代码不完美没关系，README 标注 WIP）
    ↓
2. 部署到 Railway（免费，验证线上可运行）
    ↓
3. 持续迭代（补真实数据 → 接 LLM → 前端重构）
    ↓
4. 面试时直接展示线上 Demo
```
