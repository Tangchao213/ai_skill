# ai_skill

唐超 (Tangchao) 的 Codex / Claude Code 自定义 Skill 集合。

## tc-cpp-workflow（唐超 C/C++ 开发流程）

C/C++ 开发按以下顺序推进：

1. 生成 Markdown 需求文档，等待用户确认。
2. 根据需求生成详细方案文档，必要时比较多个方案，等待用户确定方案。
3. 生成并展示改动前后的 UML 对比与修改后的目录树，说明具体变化。
4. 修改代码并完成代码审查和相关验证。

任务设计文档统一保存在用户打开的项目顶层 `tycho_local_documents/<任务目录>/`，只留本地，不提交到版本库。

### 安装到 Codex 项目

```bash
mkdir -p <你的项目>/.agents/skills
cp -r tc-cpp-workflow <你的项目>/.agents/skills/
```

在目标项目中使用 `$tc-cpp-workflow`，或在匹配的 C/C++ 开发任务中自动选用。技能入口见 [SKILL.md](tc-cpp-workflow/SKILL.md)。

## tc-cpp-style

个人 C++ 编码风格 Skill，主要用于 ROS 2 / rclcpp 开发。核心理念：**名字按 ROS 2 写，缩进按个人风格写。**

适用范围：只用于自己从 0 到 1 新开发、负责维护的功能或模块；修改已有模块时沿用原有风格，已有模块转为自己单独负责时，确认后才整体改风格。

- **命名规则 → ROS 2 官方约定**：类/类型 `CamelCase`、函数/变量 `snake_case`、成员变量末尾下划线 (`timer_`)、模板参数 `XxxT` (`MessageT`)、`enum class` 成员 `CamelCase`、宏 `ALL_CAPS`。
- **缩进/排版 → 个人风格**：4 空格缩进、Allman 花括号（左括号独占一行）、访问修饰符在类内缩进、构造函数初始化列表与签名同一行、指针/引用的 `*`/`&` 贴变量名 (`int *ptr`、`int &value`)、`int main (int argc, char *argv[])`。

### 安装

把该目录复制到 Claude Code 的 skills 目录即可：

```bash
# 用户级（对所有项目生效）
cp -r tc-cpp-style ~/.claude/skills/

# 或项目级（仅对某个项目生效）
cp -r tc-cpp-style <你的项目>/.claude/skills/
```

重启 Claude Code 会话后，可用 `/tc-cpp-style` 调用，或在编写 C++ 时自动应用。

## karpathy-guidelines

减少 LLM 常见编码错误的行为准则，源自 [Andrej Karpathy 的观察](https://x.com/karpathy/status/2015883857489522876)，MIT 许可（来自 [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)）。在编写、审查或重构代码时使用，帮助避免过度设计、做外科手术式的最小改动、显式说明假设、定义可验证的成功标准。

- **先想后写**：显式说明假设，有歧义先问，不默默选一种实现。
- **简洁优先**：只写解决问题的最小代码，不做投机性抽象。
- **外科手术式修改**：只动必须动的地方，匹配既有风格，不顺手「改进」无关代码。
- **目标驱动**：把任务转化为可验证的成功标准，循环执行直到验证通过。

### 安装

```bash
# 用户级（对所有项目生效）
cp -r karpathy-guidelines ~/.claude/skills/

# 或项目级（仅对某个项目生效）
cp -r karpathy-guidelines <你的项目>/.claude/skills/
```

重启 Claude Code 会话后，可用 `/karpathy-guidelines` 调用，或在写/审/重构代码时自动应用。
