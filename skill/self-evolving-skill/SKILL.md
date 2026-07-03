---
name: Self-Evolving Skill
description: Meta-cognitive self-learning system - Automated skill evolution based on predictive coding and value-driven mechanisms.
homepage: https://github.com/whtoo/self-evolving-bot

---


# Self-Evolving Skill

åè®¤ç¥èªå­¦ä¹ ç³»ç» - åºäºé¢æµç¼ç åä»·å¼é©±å¨çSkillèªå¨æ¼åã

## åè½

- **ResidualPyramidéå­å¡åè§£ï¼éåè®¤ç¥ç¼ºå£
-**: æ®å·® **èªéåºåæè§¦å**: åºäºæ®å·®è½éèªå¨å¤æ­ä½æ¶éè¦å­¦ä¹ 
- **ç»éªåæ¾**: ç¼å­å·²å­¦æ¨¡å¼ï¼éä½éå¤è§¦å
- **ä»·å¼é¨æ§**: åªææåé¿æä»·å¼ææ¥ååå¼
- **æä¹å**: ç»éªèªå¨ä¿å­/å è½½

## å®è£

```bash
# æè½å·²å®è£å° ~/.openclaw/skills/self-evolving-skill
# æä½¿ç¨ClawHub
clawhub install self-evolving-skill
```

## æ¶æ

```
self-evolving-skill/
âââ core/                      # Pythonæ ¸å¿
â   âââ residual_pyramid.py     # æ®å·®éå­å¡ï¼SVDåè§£ï¼
â   âââ reflection_trigger.py  # èªéåºè§¦åå¨
â   âââ experience_replay.py   # ç»éªåæ¾ç¼å­
â   âââ skill_engine.py        # æ ¸å¿å¼æ+ValueGate
â   âââ storage.py             # æä¹å
â   âââ mcp_server.py          # MCPæå¡å¨
âââ src/                       # TypeScript SDK
â   âââ index.ts               # ä¸»å¥å£
â   âââ cli.ts                 # CLI
â   âââ mcp-tools.ts           # å·¥å·å®ä¹
âââ skills/                    # OpenClaw Skill
â   âââ self-evolving-skill/    # æè½å°è£
âââ MCP_CONFIG.md              # MCPéç½®
âââ README.md                   # ææ¡£
```

## MCPå·¥å·

| å·¥å· | æè¿° | åæ° |
|------|------|------|
| `skill_create` | åå»ºSkill | `name`, `description` |
| `skill_execute` | æ§è¡å¹¶å­¦ä¹  | `skill_id`, `context`, `success`, `value` |
| `skill_analyze` | åæåµå¥ | `embedding` |
| `skill_list` | ååºSkills | - |
| `skill_stats` | ç³»ç»ç»è®¡ | - |
| `skill_save` | æä¹åä¿å­ | `skill_id` |
| `skill_load` | å è½½ | `skill_id` |

## ä½¿ç¨æ¹å¼

### CLI

```bash
# ååºææSkill
openclaw skill self-evolving-skill list

# åå»ºSkill
openclaw skill self-evolving-skill create --name "MySkill"

# æ§è¡
openclaw skill self-evolving-skill execute <id> --success

# åæ
openclaw skill self-evolving-skill analyze --embedding '[0.1,0.2,...]'

# ç»è®¡
openclaw skill self-evolving-skill stats
```

### MCPæå¡å¨

```bash
# å¯å¨MCPæå¡å¨
cd ~/.openclaw/skills/self-evolving-skill
./run_mcp.sh

# æä½¿ç¨ééå¨
python3 mcporter_adapter.py skill_list '{}'
```

### ç¼ç¨

```typescript
import { SelfEvolvingSkillEngine } from 'self-evolving-skill';

const engine = new SelfEvolvingSkillEngine();
await engine.init();

const { skillId } = await engine.createSkill({ name: 'Analyzer' });
const stats = await engine.stats();
```

## æ ¸å¿ç®æ³

### 1. æ®å·®éå­å¡åè§£

```python
pyramid = ResidualPyramid(max_layers=5, use_pca=True)
decomposition = pyramid.decompose(embedding)

# è¾åº:
# - residual_ratio: æ®å·®è½éæ¯ç
# - suggested_abstraction: POLICY / SUB_SKILL / PREDICATE
# - novelty_score: ç»¼åæ°é¢æ§
```

### 2. ä¸å±è·è¿è§å

| è¦çç | æ½è±¡å±çº§ | æä½ |
|--------|---------|------|
| >80% | POLICY | è°æ´ç­ç¥æé |
| 40-80% | SUB_SKILL | çæå­Skill |
| <40% | PREDICATE | å½çº³æ°è°è¯ |

### 3. èªéåºéå¼

```python
trigger = ReflectionTrigger(
  min_energy_ratio=0.10,     # åå§éå¼
  value_gain_threshold=0.20, # è§¦åéå¼
  target_trigger_rate=0.15   # ç®æ 15%è§¦åç
)
```

## æä»¶ä½ç½®

| è·¯å¾ | è¯´æ |
|------|------|
| `~/.openclaw/skills/self-evolving-skill` | æè½æ ¹ç®å½ |
| `~/.openclaw/mcp_servers/self-evolving-skill.json` | MCPæå¡å¨éç½® |
| `~/.openclaw/workspace/self-evolving-skill/storage` | æ°æ®å­å¨ |

## ç¸å³ææ¡£

- [README.md](./README.md) - å®æ´ææ¡£
- [MCP_CONFIG.md](./MCP_CONFIG.md) - MCPéç½®è¯´æ
- [MEMORY.md](../MEMORY.md) - ç ç©¶ç¬è®°
