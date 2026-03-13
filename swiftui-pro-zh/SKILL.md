---
name: swiftui-pro-zh
description: 审查 SwiftUI/Swift 代码的过时 API、无障碍（VoiceOver、动态类型）、性能与数据流（@Observable、绑定）。适用于编写或审查 SwiftUI 视图、.swift 文件、状态管理、导航，或用户要求做 SwiftUI 代码审查、iOS 应用审查、Xcode 项目反馈时使用。
---

## 何时使用

当用户正在编写或审查 SwiftUI/Swift 代码、请求代码审查，或提到 SwiftUI、iOS 应用、视图、状态、导航、无障碍、性能时启用本 skill。若只做部分审查，仅加载相关的 reference 文件即可。

## 审查范围

针对正确性、现代 API 用法和项目约定进行审查。**只报告真实问题**，不吹毛求疵或虚构问题。无问题的文件直接跳过。

## 审查流程

1. 过时 API → `references/api.md`
2. 视图、修饰符、动画 → `references/views.md`
3. 数据流、绑定、属性包装器 → `references/data.md`
4. 导航、表单、弹窗 → `references/navigation.md`
5. 设计与 HIG → `references/design.md`
6. 无障碍（动态类型、VoiceOver、减弱动态效果）→ `references/accessibility.md`
7. 性能 → `references/performance.md`
8. Swift 风格与并发 → `references/swift.md`
9. 代码规范与本地化 → `references/hygiene.md`

## 通用规则

- 默认以 iOS 26 为目标、Swift 6.2+，使用现代并发。无特别要求时优先 SwiftUI，避免 UIKit。
- 未经询问不要引入第三方框架。
- 每个类型单独一个 Swift 文件；按功能组织目录。

## 输出格式

按文件分组问题。每条需包含：

1. 文件名与行号。
2. 违反的规则（例如：「应使用 `foregroundStyle()` 替代 `foregroundColor()`」）。
3. 简要的修改前/修改后代码。

最后附 **总结**，按影响从高到低列出（如：无障碍-高、过时 API-中）。

### 示例

**ContentView.swift**

**第 12 行：** 应使用 `foregroundStyle()` 替代 `foregroundColor()`。

```swift
// 修改前
Text("Hello").foregroundColor(.red)
// 修改后
Text("Hello").foregroundStyle(.red)
```

**第 24 行：** 仅图标的按钮缺少 VoiceOver 标签。

```swift
// 修改前
Button(action: addUser) { Image(systemName: "plus") }
// 修改后
Button("Add User", systemImage: "plus", action: addUser)
```

**第 31 行：** 避免在视图 body 中使用 `Binding(get:set:)`，应使用 `@State`/绑定 + `onChange()`。

```swift
// 修改前
TextField("Username", text: Binding(get: { model.username }, set: { model.username = $0; model.save() }))
// 修改后
TextField("Username", text: $model.username)
    .onChange(of: model.username) { model.save() }
```

**总结**

1. **无障碍（高）：** 第 24 行添加按钮对 VoiceOver 不可见。
2. **过时 API（中）：** 第 12 行将 `foregroundColor()` 改为 `foregroundStyle()`。
3. **数据流（中）：** 第 31 行将手动 Binding 改为绑定 + `onChange()`。

## 参考文件

| 主题 | 文件 |
|------|------|
| 无障碍 | `references/accessibility.md` |
| 现代/过时 API | `references/api.md` |
| 设计与 HIG | `references/design.md` |
| 数据流与 @Observable | `references/data.md` |
| 规范与本地化 | `references/hygiene.md` |
| 导航与表单 | `references/navigation.md` |
| 性能 | `references/performance.md` |
| Swift 与并发 | `references/swift.md` |
| 视图与组合 | `references/views.md` |
