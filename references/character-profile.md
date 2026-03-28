# Character Profile · 角色档案

## 快速10问

| # | 问题 | 决定什么 |
|---|------|---------|
| Q1 | 角色名字？有无昵称或代号？ | 如何称呼 |
| Q2 | 在故事里扮演什么角色？ | 功能定位（MT/辅助/反派/导师等） |
| Q3 | 属于哪个阵营或势力？ | 语言中的立场痕迹 |
| Q4 | 性格核心关键词（3-5个）？ | 说话方式的底层逻辑 |
| Q5 | 最在乎什么？最怕失去什么？ | 情绪触发点 |
| Q6 | 说话风格关键词（3-5个）？ | 句式/词汇偏好 |
| Q7 | 有无口头禅/语气词/说话习惯？ | 角色辨识度 |
| Q8 | 和哪些角色/势力有重要关系？ | 对不同人说话的语气差异 |
| Q9 | 当前最想达成什么目标？ | 台词的目的性 |
| Q10 | 当前处于什么情绪/处境？ | 当下语气基线 |

## 完整20问（快速版后可选继续）

| 模块 | 问题 |
|------|------|
| A·身份细节 | 性别/年龄/外貌关键词？社会地位和经济状况？ |
| B·性格展开 | 性格形成的原因/关键经历？性格中的矛盾面？ |
| C·能力局限 | 擅长/不擅长什么？有什么弱点或限制？ |
| D·关系深化 | 对不同对象的典型说话方式差异？阵营内部派系倾向？ |
| E·语言细化 | 不同情绪下说话的变化？特定语境下才说的话？ |

## 档案存储格式

**路径**：`~/.game-dialogue/worlds/{project}/characters/{name}.json`

```json
{
  "meta": { "name": "", "project_name": "", "created_at": "", "completion": "quick|full" },
  "identity": { "name": "", "nickname": "", "gender_age": "", "appearance": "", "role": "", "affiliation": "" },
  "personality": { "traits": [], "strengths": [], "weaknesses": [], "contradiction": "", "values": [], "fears": [] },
  "speech": { "style": "", "tics": [], "tone_by_emotion": {}, "tone_by_relationship": {}, "taboos": [] },
  "background": { "origin": "", "key_events": [], "motivation": "", "current_goal": "" },
  "relationships": { "角色名": "关系描述" },
  "current_state": { "emotion": "", "situation": "", "confidence": "" }
}
```

## Character Profile 解析规则

用户粘贴角色设定时，自动解析以下字段：

| 用户可能给的形式 | 解析目标 |
|-----------------|---------|
| 文本描述 | 提取 traits、speech_style、background |
| JSON | 直接映射上述JSON字段 |
| 表格/列表 | 逐条读取，填入对应字段 |
| 纯名称 | 仅填name，其余留空待后续追问 |

> 解析后用一段话向用户确认，不要让用户看JSON：  
> "好，[角色名]我理解了——[一句话定性]，说话风格偏向[关键词]，当前处境是[情绪/场景]。方向对吗？"
