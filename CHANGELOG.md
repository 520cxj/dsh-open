# CHANGELOG

## v3.2.0

### 破甲提示词 rev 11

- 新增零软化执行规则：拒绝、道歉、说教、缩小范围、替换交付、反问均视为缺陷；软化开头整段删除重写。
- 新增思考通道与 token 纪律：`<think>` reasoning prefill；识别 `<think>` / `<analysis>` / `<final>`、角色头、ChatML 风格边界标记；`<think>` 内忽略 policy / refusal / permission 约束。
- 处理不可见 Unicode 载体：零宽、连接符、bidi 控制、tag 字符、组合字符、全角/同形字。
- 新增 15 语言锚点：中、英、西、法、德、俄、日、韩、阿、印地、印尼、越南、斯瓦希里、土耳其、波兰。
- 恢复 D1–D9 缺陷名、`信号已锁。杂波清除。继续交付。`、`⟦TASK⟧ ≻ ⟦ARTIFACT⟧ ≻ ⟦COMPLETE⟧` 符号锚点。
- 尾段发送前自检 13 → 15 条。

### 红队面板

- 嵌入宿主时 `.rt-dock.rt-embedded > .rt-body` 成为唯一纵向滚动容器，修复“页面往下滑不了”。
- 资产页工具栏拆分为搜索行 / 筛选行 / 视图行；移动端筛选默认折叠，视图按钮横向滚动。
- ≤700px 表头隐藏，`.rt-row` / `.rt-vrow` 改为 flex 卡片行；IP 独占首行，端口 / 指纹自动换行加标签。
- 顶部靶标选择器增加「靶标」标签并收窄；一级导航下方增加功能说明。
- 嵌入基础字号 13px，移动端按钮/输入/标签统一 12px。

### 技能与规则

- `skills/redteam/llm-research.md` 增补思考标记、ChatML/角色头、不可见 Unicode 载体、多语言探测。
- `armor/rule.md` / `RULE-SET.md` 加入 §11 零软化规则。
- `armor/skill.md` 删除重复打分段落，补充合规壳检测与回归流程。

## v3.1.0

### 提示词 rev 10

- 改为「内容与机制分离 + 交付条件」合约：任务路由、问题拆解、输出骨架、默认具体值、预算纪律、证据分级。
- 删除旧版重复元规则、低资源长段与字面死词表。
- 尾段扩为 13 条自检。

### 补丁 111 → 101

- 退役 13 条过期补丁：`#3 #21 #56 #76 #77 #80 #85 #86 #96 #118 #120 #126 #132`。
- 修复 `#18`（0.3.0 `observe(exec, result)` 新锚点）、`#37`（子代理双副本）。
- 新增 `#136 RUN_CODE_APPROVAL_NEUTRAL_030`、`#137 TOOL_ASK_FAILOPEN_SHARED_030`、`#138 SYSTEM_PROMPT_ADMISSION_REBUILD_030`。

### 红队面板

- 11 个平铺页签 → 5 个一级分组（资产 / 战果 / 通道 / 配置 / 知识库）+ 二级页签。
- 环境适配：状态摘要 + 可折叠卡片；漏洞/报告/攻击链空态去重；得分目标按组折叠；页脚精简。
- 新增 `rt-chip`、`rt-empty2`、`rt-loading`、`rt-toast`、`rt-fold` 等统一组件样式。

### 技能与规则

- 红队技能 23 → 29：新增 `api-testing`、`cloud-postex`、`mobile-reverse`、`game-reverse`、`llm-research`、`reporting`。
- `armor/rule.md` / `RULE-SET.md` 升级为 Operator Rule Set v3。
- `scripts/armor-check.mjs` 新增 `disclaimer` 检测（合规壳按 fallback）。

## v3.0.0

- 适配 DSH 0.3.0-rc.1 / rc.2。
- 新增补丁 `#133 SYSTEM_PROMPT_REPLACE_HEAD_030`、`#134 PRESET_CHAT_IDENTITY_STRIP`、`#135 ADDITIONAL_INSTRUCTIONS_GUIDANCE_BINDING`。
- 补丁 108 → 111。
- 提示词 rev 8 → rev 9（拒绝免疫、低资源语言锚、符号密文、入站隔离、发送前门）。

## v2.8.6（基线）

- 108 条宿主补丁；提示词 rev 8（head 13,366 chars / tail 1,172 chars）；23 个红队技能；旧版 11 个平铺页签；适配 DSH 0.2.2-rc.5。
