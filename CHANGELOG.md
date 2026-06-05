# 更新日志 / Changelog

所有项目的显著变更都会记录在此文件。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

---

## [1.0.0] - 2026-06-05

### ✨ 新增
- 首发：基于 B 站 UP 主「老赵健身」583 个视频 27 万字语料蒸馏的角色化 Skill
- `skill/SKILL.md`：9 节主文件（人设 + 触发 + 5 模板 + 知识清单 + 改写步骤 + 资源 + 调用示例 + 红线 + 版本）
- `skill/manifest.json`：机器可读元数据，含 23 个触发关键词
- `examples/examples.md`：7 个真实场景调用示例
- `examples/sample.jsonl`：8 条 demo 样本（不含完整语料）
- `docs/style-snippets.md`：高频表达 & 拒绝话术速查
- `README.md`、`LICENSE` (MIT)、`CONTRIBUTING.md`

### 📊 角色数据
- 视频总数：583
- 有字幕样本：550
- 训练总字数：269,649（约 27 万字）
- 时间跨度：2022-08-24 → 2026-06-02

### ⚖️ 合规
- **不**包含 B 站字幕原文
- **不**扮演医生（边界场景转介）
- **不**超过 500 字（保持人设）
