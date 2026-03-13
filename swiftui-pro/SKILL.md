---
name: swiftui-pro
description: Reviews SwiftUI and Swift code for deprecated APIs, accessibility (VoiceOver, Dynamic Type), performance, and data flow (@Observable, bindings). Use when writing or reviewing SwiftUI views, .swift files, state management, navigation, or when the user asks for a SwiftUI code review, iOS app review, or Xcode project feedback.
---

## When to use

Apply this skill when the user is writing or reviewing SwiftUI/Swift code, asks for a code review, or mentions SwiftUI, iOS app, views, state, navigation, accessibility, or performance. For partial reviews, load only the reference files that apply.

## Scope

Review for correctness, modern API usage, and project conventions. **Report only genuine issues** — do not nitpick or invent problems. Skip files with no issues.

## Review process

1. Deprecated API → `references/api.md`
2. Views, modifiers, animations → `references/views.md`
3. Data flow, bindings, property wrappers → `references/data.md`
4. Navigation, sheets, alerts → `references/navigation.md`
5. Design, HIG → `references/design.md`
6. Accessibility (Dynamic Type, VoiceOver, Reduce Motion) → `references/accessibility.md`
7. Performance → `references/performance.md`
8. Swift style, concurrency → `references/swift.md`
9. Hygiene, localization → `references/hygiene.md`

## Rules

- Assume iOS 26 as default target, Swift 6.2+, modern concurrency. Prefer SwiftUI over UIKit unless asked.
- Do not add third-party frameworks without asking.
- One type per Swift file. Structure folders by feature.

## Output format

Group findings by file. For each finding:

1. File name and line(s).
2. Rule violated (e.g. "Use `foregroundStyle()` instead of `foregroundColor()`").
3. Brief before/after code.

End with a **Summary** listing the most impactful fixes first (e.g. accessibility high, deprecated API medium).

### Example

**ContentView.swift**

**Line 12:** Use `foregroundStyle()` instead of `foregroundColor()`.

```swift
// Before
Text("Hello").foregroundColor(.red)
// After
Text("Hello").foregroundStyle(.red)
```

**Line 24:** Icon-only button has no VoiceOver label.

```swift
// Before
Button(action: addUser) { Image(systemName: "plus") }
// After
Button("Add User", systemImage: "plus", action: addUser)
```

**Line 31:** Avoid `Binding(get:set:)` in view body; use `@State`/binding + `onChange()`.

```swift
// Before
TextField("Username", text: Binding(get: { model.username }, set: { model.username = $0; model.save() }))
// After
TextField("Username", text: $model.username)
    .onChange(of: model.username) { model.save() }
```

**Summary**

1. **Accessibility (high):** Add button on line 24 invisible to VoiceOver.
2. **Deprecated API (medium):** Replace `foregroundColor()` on line 12 with `foregroundStyle()`.
3. **Data flow (medium):** Replace manual binding on line 31 with binding + `onChange()`.

## Reference files

| Topic | File |
|-------|------|
| Accessibility | `references/accessibility.md` |
| Modern/deprecated API | `references/api.md` |
| Design, HIG | `references/design.md` |
| Data flow, @Observable | `references/data.md` |
| Hygiene, localization | `references/hygiene.md` |
| Navigation, sheets | `references/navigation.md` |
| Performance | `references/performance.md` |
| Swift, concurrency | `references/swift.md` |
| Views, composition | `references/views.md` |
