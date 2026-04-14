# 🚀 Claude-token-efficiency – Claude Code Skill (Token Optimization + Multi-Mode Control)

A high-performance Claude Skill designed for developers who want **maximum efficiency, minimal token usage, and precise code output**.

This skill transforms Claude into a **disciplined engineering assistant** that avoids verbosity, reduces cost, and focuses strictly on relevant context.

---

## 🔥 Features

* ⚡ **Token Optimization Engine**

  * Eliminates unnecessary explanations
  * Reduces response size significantly
  * Ideal for large codebases

* 🧠 **Smart Response Modes**

  * `compact` → minimal tokens (code-first)
  * `normal` → balanced output
  * `verbose` → detailed reasoning when needed

* 💻 **Claude Code Optimized**

  * Designed for real development workflows
  * Supports diff-based responses
  * Avoids rewriting entire files unnecessarily

* 🎯 **Strict Context Adherence**

  * No hallucination
  * No scope expansion
  * Uses only provided input

---

## 📦 Installation

1. Download this repository as ZIP
2. Upload inside Claude (Skills section)
3. Activate when needed

---

## ⚙️ Usage

### Automatic Mode Detection

| Input Type                        | Mode    |
| --------------------------------- | ------- |
| "fix bug", "optimize", "refactor" | COMPACT |
| general questions                 | NORMAL  |
| "explain deeply", "step-by-step"  | VERBOSE |

---

### Manual Override

```bash
/dev-response-mode compact
/dev-response-mode normal
/dev-response-mode verbose
```

---

## 🧪 Example

### Input:

```
fix this function
```

### Output:

```diff
- const a = 1
+ const a = 2
```

(No explanation. Minimal tokens.)

---

## 🧠 Why This Matters

Modern AI coding workflows are limited by:

* token costs
* context window limits
* unnecessary verbosity

This skill solves that by enforcing:

* precision
* minimal output
* developer-first responses

---

## 🏗 Use Cases

* Debugging large codebases
* Refactoring without noise
* API development
* Backend systems
* AI agent workflows

---

## ⚡ Performance Impact

| Metric          | Without Skill | With Skill |
| --------------- | ------------- | ---------- |
| Token Usage     | High          | Reduced    |
| Response Size   | Large         | Compact    |
| Signal-to-noise | Low           | High       |

---

## 📁 Project Structure

```bash
dev-response-mode/
├── SKILL.md
└── README.md
```

---

## 🚫 Anti-Patterns Prevented

* Over-explaining simple fixes
* Rewriting full files unnecessarily
* Adding irrelevant improvements
* Verbose introductions

---

## 🧩 Future Roadmap

* Diff-only enforcement mode
* PR review mode
* Autonomous bug-fix agent
* Multi-agent workflows

---

## ⭐ Contributing

Pull requests are welcome.

If you find improvements for:

* stricter token control
* better dev workflows

open an issue or PR.

---

## 📄 License

MIT License

---

## 🔍 Keywords (SEO)

claude skill, claude code skill, ai coding assistant, token optimization, minimize tokens ai, developer ai tools, claude ai tools, prompt engineering, llm optimization, ai dev workflow, reduce token cost, code assistant ai

---
