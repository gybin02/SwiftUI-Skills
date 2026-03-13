# SwiftUI Agent Skill

Agent skill for AI coding assistants: write modern SwiftUI with correct API usage, design, performance, and accessibility. Covers navigation, layout, animations, state management, VoiceOver, deprecated API, and common LLM mistakes.

<p align="center">
    <img src="https://img.shields.io/badge/iOS-26+-2980b9.svg" alt="iOS 26+" />
    <img src="https://img.shields.io/badge/Swift-6.2+-8e44ad.svg" alt="Swift 6.2+" />
</p>

## 提供的 Skill

| 名称 | 说明 |
|------|------|
| `swiftui-pro` | 英文版，适合英文对话与提示词 |
| `swiftui-pro-zh` | 中文版，适合中文对话（如「帮我审查这段 SwiftUI 代码」）时更好匹配 |

## Install

Install into Claude Code, Codex, Gemini, Cursor, etc.:

```bash
# 英文版
npx skills add <this-repo-url> --skill swiftui-pro

# 中文版（推荐中文用户）
npx skills add <this-repo-url> --skill swiftui-pro-zh
```

If `npx` is not found, install Node (e.g. `brew install node`). You can clone the repo and install the skill manually if preferred.

## Use

- **Slash command:** e.g. `/swiftui-pro` or `/swiftui-pro-zh` (Claude), `$swiftui-pro` or `$swiftui-pro-zh` (Codex).
- **Partial review:** e.g. `/swiftui-pro Check for deprecated API` or `$swiftui-pro-zh 只查无障碍`.
- **Natural language (EN):** e.g. “Use the SwiftUI Pro skill to look for performance problems.”
- **自然语言（中文）：** 如「用 SwiftUI Pro 审查一下这段视图代码」「帮我看看有没有过时 API」。

## What it checks

- Deprecated API and modern replacements
- View structure, composition, and animation
- Data flow, `@Observable`, and property wrappers
- Navigation (`NavigationStack` / `NavigationSplitView`), sheets, alerts
- Design and Human Interface Guidelines
- Accessibility (Dynamic Type, VoiceOver, Reduce Motion)
- Performance (e.g. avoiding `AnyView`, view extraction)
- Swift style and concurrency
- Code hygiene and localization

## Contributing

- Keep Markdown concise to respect token budgets.
- Add only what the model does not already know (edge cases, soft deprecations).
- Contributions under MIT license.

## License

MIT. Commercial use, modification, distribution, and private use permitted.
