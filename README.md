<h1 align="center">Agent Global Rules</h1>

<p align="center">
  <b>给 AI 编码代理的一套可执行全局规则</b><br/>
  质量约束 × 判断原则 —— 复制即用，不绑定工具与模型
</p>

<p align="center">
  <img src="https://img.shields.io/badge/类型-Rules%20Pack-4C8BF5?style=flat-square" alt="Type"/>
  <img src="https://img.shields.io/badge/适用-Trae%20%C2%B7%20Cursor%20%C2%B7%20Claude%20Code-00C853?style=flat-square" alt="Platform"/>
  <img src="https://img.shields.io/badge/版本-v1.0.0-7E57C2?style=flat-square" alt="Version"/>
  <img src="https://img.shields.io/badge/许可-MIT-26A69A?style=flat-square" alt="License"/>
</p>

> 把“AI 应该怎么干活”写成**可执行、可检查**的规则，而不是口号。

---

## 🧭 它解决什么

AI 编码代理有几个稳定出现的毛病：

- 顺着你说，不指出错误；
- 为了快而过度简化，或者为了“优雅”而过度设计；
- 把推测说成结论，不标不确定；
- 只修表面，不碰根因，也不说明这是权宜之计；
- 一说重构就停不下来，不评估成本。

这套规则把上述问题变成**默认约束 + 例外申报机制**：默认执行，做不到可以，但必须说明放弃了什么、为什么、影响是什么。

---

## 📦 包含什么

| 规则 | 解决什么 | 文件 |
|---|---|---|
| **项目开发质量约束** | 十条质量指标（可读性、可维护性、可扩展性……），配「遵循或说明」机制 | [`rules/01-quality.md`](rules/01-quality.md) |
| **判断与执行原则** | 反谄媚、准确优先、根治 vs 权宜、最终决定权 | [`rules/02-judgment.md`](rules/02-judgment.md) |

两份规则互相独立，可以只取一份用。

---

## 🚀 怎么用

### 方式一：用户级全局规则（推荐）

把你需要的那份内容，整份粘贴到 AI 客户端的 **Rules / 全局规则 / Custom Instructions** 里。适用于 Trae、Cursor 等带用户级规则的客户端。

### 方式二：项目级规则

放进项目的规则目录，例如 `.trae/rules/`、`.cursor/rules/` 或 `AGENTS.md` 引用的文件。只对该项目生效。

### 方式三：系统提示词

判断与执行原则很短，可以直接作为 system prompt 的一部分，放在角色设定之后。

> 建议：全局只放**跨项目通用**的规则；具体目录结构、技术栈约定放项目级，避免全局规则膨胀。

---

## 🧱 设计原则

1. **一事一文件**：一份规则只回答一类问题，便于单独启用、单独修改。
2. **可执行**：写清触发条件与例外申报方式，不写“要注意质量”这类空话。
3. **有边界**：明确适用范围与不适用场景，防止规则被机械套用。
4. **可版本化**：每次修改记录到 `CHANGELOG.md`，使用者能判断自己用的是哪一版。
5. **不绑定**：不依赖特定客户端、模型或本地路径。

---

## 🌱 如何扩展

这套仓库按“规则性质”扩展，不按内容主题堆叠。

**新增一份同类规则：**

1. 复制 [`rules/_template.md`](rules/_template.md)；
2. 按序号命名，例如 `rules/03-xxx.md`；
3. 在下方「规则索引」加一行；
4. 在 `CHANGELOG.md` 记录新增。

**修改现有规则：**

- 直接改对应文件，不新建副本；
- 在 `CHANGELOG.md` 写清改了什么、为什么；
- 兼容性变化（比如新增强制项）升主版本号。

**不要做的事：**

- 不要把多份规则合并成一个大文件，单独启用的能力会消失；
- 不要为每个规则单独建仓库，维护成本高于收益。

---

## 📚 规则索引

| 序号 | 规则 | 一句话 |
|---|---|---|
| 01 | [项目开发质量约束](rules/01-quality.md) | 十条质量指标 + 遵循或说明 |
| 02 | [判断与执行原则](rules/02-judgment.md) | 判断优先于认同，准确优先于顺耳 |

> 新增规则时，请同步更新这张表。

---

## 📄 License

MIT，见 [LICENSE](LICENSE)。
