# 青少年 AI 通识课 · 课程内容库

> 半人马少年营 · 开通 AI 通识课程的核心内容源。
> 面向 8–18 岁青少年，由开源课程库知识点重新改写 + FIDSL 项目训练构成。

**状态：私有内部库。** 尚未建公开仓、未部署、未对外发布。供团队与 agent 后续管理/批量生成使用。

---

## 这个库是什么

| 项 | 说明 |
|---|---|
| 内容源 | `content/` — 8 大课分册 + 全本合订（Markdown，唯一事实源） |
| 页面样张 | `samples/` — 第 3 课 HTML 样张（纯自包含、无外部依赖、无 script） |
| 设计规范 | `design/` — brief、实施计划、改写规范、校验报告 |
| 原始素材 | `archive/` — 逐字原文备份（内部核对底本，**不对外分发**） |

**内容规模**：181 课、8 大课、约 31.2 万字。每课末尾附 FIDSL 项目训练（Feel / Imagine / Do / Share / Loop）。

**FIDSL**：前四步出自 DFC（Design for Change），Loop 为半人马实践；定义见 `ouraca/centaurX/docs/round3-fidsl-rebrand.md`。

---

## 与 CentaurX 主站的关系

- 本库是**独立私有库**，与 `ouraca/centaurX` 平级。内容与呈现解耦：本库只存内容源，不改主站代码。
- dsh 编排器硬绑定 `ouraca/centaurX`，**不会自动看到本库**。需要 agent 参与时，需在派活 brief 中显式给出本库路径。
- 公开预览此前通过 `centaurx-preview-deploy` 推 `ouraca.github.io/preview/...`。私有阶段**禁用**该流程。

---

## 批量生成（下一步）

课程页样式与第 3 课样张一致：明亮、圆润、大字体，纯自包含 HTML。`samples/` 中的样张为唯一版式基准。

本地工作区路径：`/Users/likejia/WorkBuddy/2026-11-11-22-31-08/课程优化/`（含 `_work/SPEC.md` 改写规范、`merge_course.py` 合并脚本）。

---

## 版权与来源

**必读**：[`ATTRIBUTION.md`](./ATTRIBUTION.md)

- 课程正文、案例、FIDSL 项目训练、页面样式均为面向青少年的**原创改写**。
- 知识点与主题顺序参考自 AGPL-3.0 开源项目，已附致谢。致谢不构成协议授权继承。
- `archive/` 中的逐字原文备份仅供内部核对，**不得对外分发**；若将来公开本库，需先剥离该目录。

**本库尚未选定对外授权协议**（私有阶段）。确定公开时再决定授权口径，不要误用上游的 AGPL。
