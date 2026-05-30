<div align="center">

# Research Planner

**面向科研项目、论文计划与阶段任务管理的规划工作台原型**  
*Research planning workspace prototype for projects, manuscripts, milestones, and weekly execution.*

![Type](https://img.shields.io/badge/type-Planning%20Workspace-blue?style=flat-square)
![Domain](https://img.shields.io/badge/domain-research%20planning-green?style=flat-square)
![Status](https://img.shields.io/badge/status-prototype-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-roadmap%20%2F%20timeline-purple?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-yellow?style=flat-square)

Part of **ResearchFlow Lab** — a local-first research productivity ecosystem for literature, manuscripts, data, and scientific visualization.

</div>

---

## 01. Overview

**Research Planner** is a prototype for planning research projects, manuscript milestones, experiment timelines, weekly actions, and long-horizon academic goals. It is intended to complement ResearchFlow Companion by focusing on planning structure rather than literature capture.

**Research Planner** 是一个科研规划工作台原型，用于组织研究项目、实验计划、论文节点、周任务和长期学术目标。它属于 ResearchFlow Lab 的规划层。

Current status: **prototype repository**.

---

## 02. Why this project exists

Research progress is not only a list of papers or tasks. It contains experiments, analysis, figures, drafts, submissions, revisions, deadlines, and personal milestones. A research planner should connect these layers into one visible timeline.

核心目标：

- Plan research projects from idea to manuscript.
- Track experiment, analysis, writing, submission, and revision milestones.
- Connect weekly execution with long-term research goals.
- Provide timeline components that can later be reused in ResearchFlow Companion.

---

## 03. Planned features

| Module | What it does | 中文说明 |
|---|---|---|
| Project Roadmap | Tracks long-term research stages | 跟踪长期科研项目阶段 |
| Manuscript Timeline | Records experiment, draft, submission, revision, acceptance, and online dates | 记录实验、写作、投稿、返修、接收和上线节点 |
| Weekly Execution | Connects weekly tasks with project milestones | 将周任务与项目节点关联 |
| Deadline Dashboard | Shows upcoming deadlines and overdue tasks | 展示即将到期和逾期任务 |
| Milestone Metrics | Computes durations between important research stages | 统计关键节点之间耗时 |
| ResearchFlow Bridge | Exports planning data to ResearchFlow Companion | 与 ResearchFlow Companion 规划模块衔接 |

---

## 04. Product philosophy

Research Planner follows four design principles:

1. **Timeline-first** — research plans should be visible across time.
2. **Milestone-aware** — experiments, drafts, reviews, and acceptance should be first-class events.
3. **Execution-linked** — weekly tasks should connect to long-term objectives.
4. **Calm planning** — planning interfaces should reduce anxiety, not create visual noise.

---

## 05. Architecture direction

```text
Research Planner
├── Project Layer
│   ├── research areas
│   ├── projects
│   ├── milestones
│   └── deadlines
├── Manuscript Layer
│   ├── experiment dates
│   ├── draft dates
│   ├── submission dates
│   ├── revision dates
│   └── acceptance dates
├── Task Layer
│   ├── weekly tasks
│   ├── action items
│   └── progress status
└── Metrics Layer
    ├── time-to-submission
    ├── time-under-review
    ├── revision duration
    └── total manuscript lifecycle
```

---

## 06. Quick start

Implementation has not yet been scaffolded.

Expected future workflow:

```bash
git clone https://github.com/groele/research-planner.git
cd research-planner
npm install
npm run dev
```

---

## 07. Recommended workflow

```text
Create project → Add manuscript or experiment milestones
               → Add weekly tasks
               → Track progress and deadlines
               → Export useful timeline data to ResearchFlow Companion
```

---

## 08. Roadmap

- [ ] Add project and milestone data schema
- [ ] Add manuscript timeline component
- [ ] Add week-based task view
- [ ] Add deadline and duration metrics
- [ ] Add ResearchFlow Companion export format
- [ ] Add visual timeline design system
- [ ] Add example research project template

---

## 09. Privacy and data ownership

Research Planner should treat research plans, manuscript status, and internal deadlines as private by default. Data should remain local unless the user explicitly exports or syncs it.

---

## 10. Related projects

- **ResearchFlow Companion** — research workflow operating system
- **WeekPlan** — lightweight weekly planning prototype
- **Zotero Weekly Plan** — Zotero-side weekly planning board
- **ManuGuide** — manuscript formatting and style checker
- **PaperPilot Pro** — academic search and publisher-page enhancement

---

## 11. License

MIT License.

Developed by **Shikun Hou / groele**.
