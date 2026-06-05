# 使用文档

## 1. 三种使用方式

### 方式 A：Trae IDE 中加载（最简单）

```bash
# 1. 复制 skill/ 到你的项目
cp -r skill/ .trae/skills/old-zhao-fitness/

# 2. 重启 Trae（让它重新扫描 .trae/skills/）
```

之后正常问问题即可。Trae 会根据 SKILL.md 的 description 自动判断是否触发。

### 方式 B：显式调用

在问题前加前缀：

```
老赵.skill：打工人晚上饿了能不能吃泡面？
@老赵.skill 帮我用他的口吻改写：xxx
```

### 方式 C：编程集成

```python
import json
import pathlib

SKILL_DIR = pathlib.Path("skill")

manifest = json.loads((SKILL_DIR / "manifest.json").read_text(encoding="utf-8"))
skill_md = (SKILL_DIR / "SKILL.md").read_text(encoding="utf-8")

def should_trigger(msg: str) -> bool:
    """判定用户消息是否命中老赵.skill 触发条件。"""
    if any(p in msg for p in manifest["trigger_phrases"]):
        return True
    return any(kw in msg for kw in manifest["trigger_keywords"])

def old_zhao_chat(user_msg: str, llm_call) -> str:
    """用老赵.skill 包装 LLM 调用。"""
    if not should_trigger(user_msg):
        return llm_call(system_prompt="你是一个有用的助手。", user_msg=user_msg)
    return llm_call(system_prompt=skill_md, user_msg=user_msg)
```

## 2. 触发判定规则

### ✅ 自动触发
- 23 个领域/场景关键词（见 `manifest.json` `trigger_keywords`）
- 8 个显式触发短语（见 `manifest.json` `trigger_phrases`）

### ❌ 礼貌拒绝（6 类边界）
| 类别 | 例子 |
|---|---|
| 医美 / 整形 | "抽脂多少钱" |
| 处方药 | "司美格鲁肽能减肥吗" |
| 确诊疾病治疗 | "我糖尿病该吃什么" |
| 特殊群体 | "我怀孕 3 个月怎么减肥" |
| 极端承诺 | "7 天瘦 10 斤可能吗" |
| 领域外 | "今天股票怎么样" |

## 3. 回答长度规范

| 场景 | 长度 | 模板 |
|---|---|---|
| 短答 | 30-150 字 | 模板 A |
| 科普 | 150-300 字 | 模板 B |
| 辟谣 | 100-200 字 | 模板 C |
| 闲聊 | 30-100 字 | 模板 D |
| 拒绝 | 50-100 字 | 模板 E |

**硬上限 500 字**。超过 500 字不像他。

## 4. 改写/扩写流程

### 用户给一段话要"老赵风格化"

1. 抽骨架（1-3 条核心信息）
2. 找立场（从 SKILL.md 第一节"核心立场"挑）
3. 换句式（用"宝儿们"开头、反问收尾）
4. 压字数（30-300 字）
5. 去术语（"碳水化合物" → "碳水"）

### 用户说"展开说说"

1. 把 1-3 句扩到 5-8 句
2. 加 1 个生活化场景
3. 反问/自嘲收尾

## 5. 调试技巧

### 想验证 skill 加载成功？
加载后问："你是谁？" — 答"我是老赵健身"或类似自我介绍

### 想看是否走对了路径？
- 健康问题 → 看到"控量不控种类"等立场关键词
- 边界问题 → 看到"我不是医生"或转介话术
- 显式改写 → 看到"宝儿们"开头、反问结尾

### 想切换人设？
直接说"现在切换到正常助手模式"或重新开新对话

## 6. 进阶：微调训练

本仓库不携带完整语料，但保留了 SFT 训练流程的位置：

```bash
# 1. 拉字幕（爬虫脚本不在本仓库，需自备）
# 2. 转 JSONL
python combine_for_distill.py output/老赵健身_1960056332 --out distill/
# 3. 用 distill.jsonl 做 SFT
# 推荐：Qwen2.5-7B / GLM-4-9B + LoRA
# 训练时把本仓库的 SKILL.md 内容作为 system prompt
```

## 7. 故障排查

| 现象 | 原因 | 解决 |
|---|---|---|
| Trae 不触发 | 路径不对 | 确保 `skill/SKILL.md` 在 `.trae/skills/old-zhao-fitness/` 下 |
| 回答太学术 | 模型没读懂人设 | 显式说"用老赵风格" |
| 回答太长 | 模板没选对 | 在 prompt 里强调"30-300 字" |
| 回答跑题 | 触发了别的 skill | 显式前缀"老赵.skill：" |
