# 新手指南：5 分钟读懂这个项目

> 👋 第一次看到这个项目？从这里开始。
> 看完你会知道：**这个项目是什么、解决什么问题、怎么用、按什么顺序读它的文件**。
>
> ⚠️ **翻译版本说明**：本文及配套 `.zh.md` 基于上游 commit `2c60614`。原文有更新时以英文版为准。

---

## 一、这个项目是什么？

**一句话**：一份给 AI 编码助手（Claude / Cursor）"立规矩"的指令文件，让它写代码时**少犯傻**。

**长一点的解释**：
你有没有用过 AI 写代码（比如让 ChatGPT、Claude、Cursor 帮你写）？你可能遇到过：

- 明明问个简单问题，它写了 200 行还没问"你到底想要什么"
- 让它修一个 bug，它顺手把不相关的代码也"改进"了
- 让它"让代码更快"，它默默选了一种解读就开始干
- 写完一通，最后发现根本不是你要的

这些都是 LLM（大语言模型）写代码时的**典型毛病**。Andrej Karpathy（OpenAI/特斯拉前 AI 大佬）公开吐槽过这些问题，本项目就是把他的吐槽**翻译成 4 条可执行的准则**，做成一个 `CLAUDE.md` 文件。

把这个文件放到你的项目里，AI 在帮你写代码前会先读一遍——相当于**给 AI 设了边界**。

---

## 二、解决什么问题？

四条准则对应四个常见痛点：

| 准则 | 解决的问题 | 通俗说 |
|------|-----------|--------|
| **编码前思考** | AI 乱猜你的意图就开干 | 写之前先问清楚 |
| **简洁优先** | AI 把简单问题做复杂 | 写够用就停，别炫技 |
| **外科手术式修改** | AI 顺手改了你没让改的 | 只动该动的，别"顺手优化" |
| **目标驱动执行** | AI 不知道做完算什么样 | 给可验证的标准，让它自己循环 |

---

## 三、项目结构

```
andrej-karpathy-skills/
│
├── 📘 README.md / README.zh.md       项目主页（中英）
├── 📗 CLAUDE.md / CLAUDE.zh.md       核心 4 条准则（给 Claude Code 读的）
├── 📕 EXAMPLES.md / EXAMPLES.zh.md   每条准则的好/坏代码对比
├── 📙 CURSOR.md / CURSOR.zh.md       Cursor 编辑器的使用说明
├── 📒 GUIDE.zh.md                     ← 你现在在这里
│
├── skills/
│   └── karpathy-guidelines/
│       ├── SKILL.md                  Agent Skill 格式的准则
│       └── SKILL.zh.md               中文版
│
├── .claude-plugin/                    Claude Code 插件清单
│   ├── marketplace.json              插件市场元信息
│   └── plugin.json                   插件配置
│
├── .cursor/
│   └── rules/
│       └── karpathy-guidelines.mdc   Cursor 自动加载的规则文件
│
├── LICENSE                           MIT 许可
└── .git/                             git 版本控制
```

### 文件说明

| 文件 | 干什么用 | 读它的对象 |
|-----|---------|-----------|
| `CLAUDE.md` | **核心**：4 条准则原文 | Claude Code（AI 工具） |
| `CLAUDE.zh.md` | 同上，中文+新手注释 | 你（人类） |
| `EXAMPLES.md` | 准则的好坏代码示例 | 你（学习用） |
| `EXAMPLES.zh.md` | 中文版示例 | 你（学习用） |
| `CURSOR.md` | Cursor 用法 | 你（Cursor 用户） |
| `CURSOR.zh.md` | 中文版 Cursor 用法 | 你（Cursor 用户） |
| `README.md` / `.zh.md` | 项目介绍 | 第一次访问的人 |
| `GUIDE.zh.md` | 阅读路径图 | 你（小白） |
| `skills/.../SKILL.md` | 同 CLAUDE.md，但是 Agent Skill 格式 | Agent Skill 兼容工具 |
| `.claude-plugin/*` | Claude Code 插件配置 | Claude Code 系统 |
| `.cursor/rules/*` | Cursor 自动加载 | Cursor 系统 |

> 💡 **新手提示：为什么同样内容要搞这么多份？**
> 因为每个 AI 工具用不同的"配置文件格式"。同一份准则要：
> - 给 Claude Code 用 → 写成 `CLAUDE.md`
> - 给 Cursor 用 → 写成 `.cursor/rules/*.mdc`
> - 作为 Agent Skill 发布 → 写成 `SKILL.md`
> - 给人看 → `EXAMPLES.md`、`README.md`
>
> 内容相同，载体不同。

---

## 四、推荐阅读顺序

按 **3 档时间预算** 给你三条路径：

### 🚀 5 分钟（只想知道核心思想）
1. 这份 `GUIDE.zh.md` 看到这里就行
2. 看一眼 [`CLAUDE.zh.md`](./CLAUDE.zh.md) 的 4 个标题（不用细读内容）

完事了。你已经知道项目是什么、要解决什么。

---

### 📖 30 分钟（认真理解一遍）
1. 读完 [`GUIDE.zh.md`](./GUIDE.zh.md)（本文）
2. [`README.zh.md`](./README.zh.md) — 项目主页
3. [`CLAUDE.zh.md`](./CLAUDE.zh.md) — **重点**，4 条准则的详细解读和注释
4. [`EXAMPLES.zh.md`](./EXAMPLES.zh.md) — 看代码示例消化原则

读完你能：
- 给别人讲清楚每条准则
- 在自己用 AI 时主动应用这些准则
- 判断 AI 给的代码是不是违反了原则

---

### 🔬 2 小时（深入用起来）
1. 上面 30 分钟的内容
2. [`CURSOR.zh.md`](./CURSOR.zh.md) — 如果你用 Cursor
3. [`SKILL.zh.md`](./skills/karpathy-guidelines/SKILL.zh.md) — Agent Skill 视角
4. **实操**：把 `CLAUDE.md` 装到你自己的某个项目里，对比装前装后 AI 的回答有什么不同
5. 翻 [Karpathy 原帖](https://x.com/karpathy/status/2015883857489522876)，看看这些观察的原始语境

---

## 五、怎么用起来？

### 场景 1：我用 Claude Code（命令行）

**方式 A：装成插件**（全局生效）
```
/plugin marketplace add forrestchang/andrej-karpathy-skills
/plugin install andrej-karpathy-skills@karpathy-skills
```

**方式 B：放到具体项目里**（只对该项目生效）
```bash
# 进入你的项目目录
cd ~/your-project

# 下载 CLAUDE.md
curl -o CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md

# 或者已经有 CLAUDE.md 想追加
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md >> CLAUDE.md
```

> 💡 **新手提示**：方式 B 推荐——你能针对每个项目调整规则，不会被全局规则限制。

### 场景 2：我用 Cursor

把本项目里的 `.cursor/rules/karpathy-guidelines.mdc` 复制到你项目的 `.cursor/rules/` 目录：
```bash
mkdir -p ~/your-project/.cursor/rules
cp .cursor/rules/karpathy-guidelines.mdc ~/your-project/.cursor/rules/
```

详细说明见 [`CURSOR.zh.md`](./CURSOR.zh.md)。

### 场景 3：我用别的 AI 工具

只要它支持读"指令文件"（不同工具叫法不一样：System Prompt、Custom Instructions、Rules、Memory……），把 [`CLAUDE.md`](./CLAUDE.md) 的内容粘贴进去就行。

---

## 六、判断准则有没有起作用

装了之后，留意 AI 行为是不是有这些变化：

✅ **生效信号**
- AI 在动手前会**先问问题**（澄清你的意图）
- AI 写出来的代码**更短**了（不再过度抽象）
- AI 改 bug 时 diff 很**干净**（不顺手改风格）
- AI 会主动说"这个方案太复杂，我们可以更简单"

❌ **没生效**
- AI 依然乱猜、乱写、乱改
- 可能是 AI 没读到 CLAUDE.md（检查文件位置和工具配置）

---

## 七、下一步建议

### 想深入理解
- 读 [`CLAUDE.zh.md`](./CLAUDE.zh.md) 完整版（带新手注释）
- 读 [`EXAMPLES.zh.md`](./EXAMPLES.zh.md) 看具体代码对比

### 想立刻用起来
- 选场景 1/2/3 之一，5 分钟装好
- 然后开一个新对话，故意给 AI 一个含糊指令，看它是不是会反问你

### 想魔改
- `CLAUDE.md` 是普通 Markdown，**直接编辑加你自己的项目规则**
- 例子：
  ```markdown
  ## 项目特定规则
  - 用 TypeScript 严格模式
  - 所有 API 都要写测试
  - 错误处理参考 src/utils/errors.ts
  ```

### 想贡献
- 改原则时记得三个文件同步：`CLAUDE.md` / `.cursor/rules/karpathy-guidelines.mdc` / `skills/karpathy-guidelines/SKILL.md`
- 翻译版（`.zh.md`）也别忘了同步

---

## 八、常见疑问

**Q: 这些准则会不会让 AI 变笨？**
A: 不会，但会让它**变慢**——它会问更多问题、写更少代码。对于琐碎任务（比如改个 typo）确实是开销，但对于非琐碎任务能减少返工。准则原文也明确说："对琐碎任务自行判断，不必走完整流程。"

**Q: 我已经在 `CLAUDE.md` 里写了项目规则，会冲突吗？**
A: 不会。这套准则设计成"可合并"——把它的内容加到你现有 `CLAUDE.md` 任意位置即可。两套规则互补：本项目管"AI 行为风格"，你的项目规则管"业务/技术约束"。

**Q: 为什么叫"Karpathy"准则？**
A: Andrej Karpathy 是知名 AI 研究者（OpenAI 创始成员、特斯拉前 AI 总监），他在 X 上吐槽 LLM 编码的几条观察被本项目作者整理成了准则。**Karpathy 本人不是这个项目的作者**，只是观察的来源。

**Q: 项目作者是谁？**
A: [forrestchang](https://github.com/forrestchang)。

---

## 九、总结

这个项目本质上是一份 **"如何让 AI 更靠谱地写代码" 的标准操作手册**。

核心就 4 句话：
> 1. **写代码前先思考**——别瞎猜
> 2. **写够用就停**——别过度设计
> 3. **只动该动的**——别顺手改
> 4. **给可验证目标**——让它自己循环

把这 4 条做到，AI 写代码的体验会显著变好。

**接下来去 [`CLAUDE.zh.md`](./CLAUDE.zh.md) 详细学习每条原则吧。**
