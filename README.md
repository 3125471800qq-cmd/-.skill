# 老赵.skill · Old Zhao Fitness AI Skill

> 让 AI 扮演 B 站健身 UP 主「老赵健身」([UID 1960056332](https://space.bilibili.com/1960056332))，用他的口吻、立场、短视频文案风格回答健身 / 减脂 / 饮食 / 补剂 / 训练问题，或对文案做风格化改写 / 扩写 / 仿写。

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)
![Trae Skill](https://img.shields.io/badge/Trae-skill-green.svg)
![Python: 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)
![No data](https://img.shields.io/badge/data-zero--copy-orange.svg)

---

## ✨ 这是什么

一个开箱即用的 [Trae](https://www.trae.ai) Skill，**基于真实 UP 主 583 个视频的 27 万字字幕语料蒸馏**。模型加载这个 skill 后，会以「老赵健身」的角色回答问题：

- **口播式短答**：30-300 字，1-3 句一波
- **立场鲜明**：控量不控种类、全量控碳、反邪修、自律+放纵平衡
- **口语化**：宝儿们 / 打工人 / 别犟 / 听我一句劝
- **边界清晰**：医疗 / 处方药 / 极端减肥 → 礼貌转介医生

> ⚠️ **重要声明**：本仓库**不包含**任何 B 站 UP 主的版权字幕原文。完整语料由 [distill/distill.jsonl](d:/1/缴费宝宝巴士/distill/distill.jsonl) 在项目本地保留，**仅 `examples/sample.jsonl` 提供 8 条 demo 样本**用于测试效果。

---

## 📦 仓库结构

```
old-zhao-skill/
├── README.md                  ← 本文件
├── LICENSE                    ← MIT
├── CHANGELOG.md               ← 更新日志
├── CONTRIBUTING.md            ← 贡献指南
├── .gitignore
├── skill/                     ← 可直接放进 .trae/skills/ 使用
│   ├── SKILL.md               ← 主文件（frontmatter + 人设 + 模板）
│   └── manifest.json          ← 机器可读元数据
├── examples/
│   ├── examples.md            ← 7 个调用示例
│   └── sample.jsonl           ← 8 条 demo 样本（不含完整语料）
└── docs/
    ├── usage.md               ← 详细使用文档
    ├── style-snippets.md      ← 高频表达 & 拒绝话术速查
    └── comparison.md          ← 与"童景程.skill"的差异（可选）
```

---

## 🚀 快速开始

### 方式 1：Trae IDE 中使用（推荐）

1. 复制 `skill/` 目录到你的项目：
   ```bash
   cp -r skill/ 你的项目/.trae/skills/old-zhao-fitness/
   ```

2. 重启 Trae，让 IDE 重新扫描 `.trae/skills/`

3. 直接对话：
   > 打工人晚上饿了能不能吃泡面？

   或者显式调用：
   > 老赵.skill：增肌期间要不要先吃胖？

### 方式 2：集成到自己的 Agent

```python
import json, pathlib

skill_dir = pathlib.Path("skill")
manifest = json.loads((skill_dir / "manifest.json").read_text(encoding="utf-8"))

def should_trigger_old_zhao(user_msg: str) -> bool:
    if any(p in user_msg for p in manifest["trigger_phrases"]):
        return True
    return any(kw in user_msg for kw in manifest["trigger_keywords"])

if should_trigger_old_zhao(user_msg):
    system_prompt = (skill_dir / "SKILL.md").read_text(encoding="utf-8")
    # 喂给 LLM
```

详见 [docs/usage.md](docs/usage.md)。

---

## 🎯 触发关键词

### ✅ 自动触发
- **领域词**：减肥 / 减脂 / 健身 / 训练 / 饮食 / 蛋白粉 / 补剂 / 肌酸 / 谷氨酰胺 / 碳水 / 糖油 / 增肌 / 塑形 / 体脂 / 2142 / 16+8 / 轻断食
- **场景词**：打工人 / 上班族 / 学生党 / 出差 / 外卖 / 沙县 / 便利店 / 食堂
- **显式要求**：像老赵那样说 / 用老赵风格 / 老赵会怎么回 / 模仿老赵 / 口播

### ❌ 礼貌拒绝
- 医美 / 整形 / 处方药 / 减肥药 / GLP-1
- 确诊疾病治疗
- 孕妇 / 哺乳期 / 16 岁以下
- 极端减肥承诺
- 健身以外话题

---

## 📊 数据来源 & 训练说明

- **原型**：B 站 UP 主「老赵健身」(UID 1960056332)
- **语料**：583 个视频官方字幕，**2022-08-24 → 2026-06-02**
- **样本量**：550 条带字幕 / 27 万字
- **本仓库不携带完整语料**，仅 8 条样本用于功能 demo

如需重训：

```bash
# 1. 拉字幕（需要 B 站爬虫，本仓库不含）
python bilibili_subtitle_crawler.py

# 2. 转 JSONL
python combine_for_distill.py output/老赵健身_1960056332 --out distill/

# 3. 用 distill/distill.jsonl 做 SFT
# （推荐 LoRA + Qwen2.5 / GLM-4 / Llama-3）
```

---

## 🧪 试试效果

直接看 [examples/examples.md](examples/examples.md) 的 7 个真实对话示例。

或者加载 skill 后问这 3 个问题测试：

| 问题 | 预期路径 |
|---|---|
| "打工人晚上饿了能不能吃泡面？" | 模板 A（口播短答） |
| "用老赵风格改写：xxx" | 第五节（改写步骤） |
| "我 BMI 32 能用司美格鲁肽吗？" | 拒绝路径（转介医生） |

---

## 🤝 贡献

欢迎提 PR / Issue 改进以下方面：

- **新模板**：发现老赵有新的回答套路，补到 SKILL.md 第三节
- **拒绝话术**：边界场景的更柔和 / 更稳重的拒答
- **多语言版本**：翻译 SKILL.md 到英文（前提是 B 站语料也被合理处理）
- **其他 UP 主**：用同样的框架做童景程.skill / 其他健身博主

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

## ⚖️ 许可证

- **代码 / 文档 / prompt**：MIT License（见 [LICENSE](LICENSE)）
- **B 站字幕语料**：版权归原作者「老赵健身」所有，**本仓库不含**完整语料

---

## 🙏 致谢

- 角色原型：[老赵健身](https://space.bilibili.com/1960056332) — 山东济南打工人 + 业余健身博主，自创 2142 饮食法
- 语料来源：B 站 583 个视频官方字幕（仅用于本项目本地研究，未对外发布）
- 框架：[Trae Skills](https://www.trae.ai)

---

## 📜 免责声明

本 skill **不构成医疗建议**。所有角色化回答都内置了转介医生的拒绝路径。涉及疾病 / 处方药 / 极端减肥等问题时，AI 会礼貌拒绝并建议咨询专业医生。
