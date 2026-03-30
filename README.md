# AstroTest (星测)

**AI-Driven Autonomous Exploratory Testing Platform**

AI 驱动的自主探索式测试平台 — 支持 Android、iOS、HarmonyOS、Web 四端统一测试，自动探索、智能缺陷检测、可视化报告，全程无需编写测试脚本。

<p align="center">
  <a href="docs/screenshots/astrotest-demo.mp4">
    <img src="docs/screenshots/仪表盘.png" width="720" alt="AstroTest Dashboard">
  </a>
  <br>
  <em>▲ 点击查看产品演示视频</em>
</p>

---

## Why AstroTest

| | |
|---|---|
| **四平台统一引擎** | Android + iOS + HarmonyOS + Web 一套平台覆盖，市场上同时支持四端的测试方案极为稀缺 |
| **AI 成本极低** | 三级决策金字塔：90% 的决策由规则引擎和状态图完成，仅 10% 调用大模型，API 成本远低于同类产品 |
| **生产级代码** | Python 57,700 行 + Vue 3 11,100 行，1,491 个单元测试，Docker / K8s 部署就绪，GitHub Actions CI/CD |
| **完整产品** | 不是框架或 SDK，而是含前端、后端、调度、报告的完整可部署产品 |
| **HarmonyOS 先发优势** | 原生鸿蒙支持，契合华为生态加速发展趋势 |

---

## Screenshots

| 仪表盘 | 测试任务 | 创建任务 | 测试报告 |
|--------|---------|---------|---------|
| ![Dashboard](docs/screenshots/仪表盘.png) | ![Tasks](docs/screenshots/测试任务.png) | ![Create](docs/screenshots/创建测试任务.png) | ![Reports](docs/screenshots/测试报告.png) |

| 知识库 | 设备管理 | 系统设置 | 登录页 |
|--------|---------|---------|--------|
| ![Knowledge](docs/screenshots/知识库.png) | ![Devices](docs/screenshots/设备管理.png) | ![Settings](docs/screenshots/系统设置.png) | ![Login](docs/screenshots/登录页.png) |

---

## Core Capabilities

### Autonomous Exploration
PAOR（Plan → Act → Observe → Reflect）探索循环，模拟资深测试工程师的探索思维，自主遍历应用界面。

### Three-Tier Decision Pyramid
```
L1 规则引擎  ████████████████████  60%  零 LLM 成本
L2 状态图    ██████████████        30%  本地计算
L3 LLM 顾问  ████                  10%  按需调用
```

### Six-Type Bug Detection
崩溃检测 · 视觉异常 · API 错误 · 逻辑缺陷 · 性能问题 · 无障碍检测 — 配合置信度分级（自动确认 / 人工审核 / 待定观察）。

### Hybrid Perception
UI 树分析（快速、结构化）+ 视觉大模型（语义理解）融合，四级降级定位器确保各种 UI 场景稳定识别。

### Document-Driven Testing
导入需求文档 → 自动生成测试用例 → 自动执行 → 输出测试报告，实现从需求到验证的全链路自动化。

---

## Architecture

```
Device Drivers (Android / iOS / HarmonyOS / Web)
       │
Perception Layer (UI Tree + Visual LLM Fusion)
       │
   ┌───┴───┐
Explorer    Detector
 3-tier       6 bug types
 decision     confidence
 pyramid      scoring
   └───┬───┘
       │
Knowledge → Test Case Gen → Execution
       │
API + Scheduler + Reports + Web UI
```

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Backend | Python 3.11+, FastAPI, SQLAlchemy 2.0 (async), Pydantic v2 |
| Task Queue | Celery + Redis, Celery Beat |
| Database | PostgreSQL 16, Alembic |
| Frontend | Vue 3, Arco Design, Pinia, Vite, TypeScript |
| AI | Claude Sonnet / GPT-4o, Qwen-VL, sentence-transformers, ChromaDB |
| Device Control | Appium (Android/iOS), HDC + uitest (HarmonyOS), Playwright (Web) |
| Infrastructure | Docker Compose, Kubernetes, NGINX, MinIO, mitmproxy |
| CI/CD | GitHub Actions (lint, test, security, build) |
| Observability | Prometheus, Sentry, structlog |

---

## Project Scale

| Metric | Value |
|--------|-------|
| Python Backend | 57,700+ lines |
| Vue 3 Frontend | 11,100+ lines |
| Unit Tests | 1,491 passing |
| Git Commits | 136 |
| Docker Compose | 5 configurations |
| K8s Manifests | 13 files |
| Implementation Plans | 6 detailed documents |

---

## What's Included

Transfer includes **all** of the following:

- Complete source code with full git history
- 6 detailed implementation plan documents + architecture overview
- 5 Docker Compose configs (dev / test / production / monitoring / override)
- 13 Kubernetes production manifests
- GitHub Actions CI/CD pipeline
- Database migration scripts (Alembic)
- Full test suite (2,149 test files)
- Prometheus + Grafana monitoring config
- Environment templates and deployment guide
- **1 month of technical support**

---

## Target Buyers

- **测试工具厂商** — 快速获得 AI 测试 + HarmonyOS 能力，扩展产品线
- **DevOps 平台公司** — 集成自动化测试模块
- **企业测试部门** — 内部测试平台建设方案
- **华为生态合作伙伴** — 原生 HarmonyOS 测试需求

---

## Status

Development complete. All 6 implementation plans fully implemented. 1,491 unit tests passing. Pending real-device validation and production deployment.

---

## Contact

Interested in acquiring this project? Reach out:

**Email**: alvin1115.hu@gmail.com

---

<p align="center">
  <sub>AstroTest — AI-powered testing, four platforms, one engine.</sub>
</p>
