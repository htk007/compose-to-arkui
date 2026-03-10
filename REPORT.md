# Technical Report: Elevating `compose-to-arkui` to a Production-Grade Tool

## Executive Summary
This report provides a comprehensive architectural and code-level analysis of the `compose-to-arkui` repository. The tool successfully implements a zero-dependency, heuristic-based conversion pipeline. However, to scale globally for production-grade applications, the tool must address current edge cases in state management, event handling syntax, and layout mapping, while introducing extensibility for complex projects.

---

## Task 1: Bugfixes and Stability Improvements

### 1. Event Handler Syntax Errors (Missing Callback Parameters)
**Current Issue:**
In `ArkUIGenerator.kt`, all event handlers are hardcoded to generate parameterless arrow functions `() => { ... }`. When parsing Compose callbacks like `onValueChange = { email = it }`, the `it` keyword is replaced with `value`, resulting in ArkTS code that references an undefined `value` variable.
```typescript
// Current Issue (Generated ArkUI)
TextInput()
  .onChange(() => { this.email = value }) // 'value' is undefined
```

**Proposed Fix:**
Dynamically inject callback parameters based on the event type. For `onChange`, supply the `value` parameter. Additionally, handle explicit lambda naming (e.g., `text ->`).
```kotlin
// Proposed Fix in ArkUIGenerator.kt
component.eventHandlers.forEach { h ->
    val ev = mapping.events[h.event.toYamlKey()] ?: return@forEach
    val callbackParams = when (h.event) {
        EventType.ON_VALUE_CHANGE -> "value"
        else -> ""
    }
    // Basic substitution handler for explicit params
    var body = toArkTS(h.handlerBody, stateNames)
    if (body.contains("->")) {
        val parts = body.split("->", limit = 2)
        val paramName = parts[0].trim()
        body = parts[1].trim().replace(paramName, "value")
    }
    append("\n${pad}${ind}.$ev(($callbackParams) => { $body })")
}
```

### 2. State Scope Hoisting and Reactivity Edge Cases
**Current Issue:**
The `ComposeParser.kt` extracts `remember { mutableStateOf(...) }` across the entire file using a global regex. This breaks down if multiple Composables in the same file have state variables with the same name, or if state is nested. Furthermore, ArkUI's `@State` does not support complex reactivity (e.g., `StateFlow`) effectively using `Any` and `null`.
```kotlin
// Current Issue (ComposeParser.kt)
Regex("""(?:var|val)\s+(\w+).+by\s+remember...""") // Matches globally and ignores scoping
```

**Proposed Fix:**
Instead of a global regex, bind state parsing to the scope of the specific `@Composable` function being converted. For `collectAsState()`, map to ArkUI's `@Provide`/`@Consume` or `@LocalStorageProp` for correct reactivity without memory leaks.
```kotlin
// Proposed Fix Concept
// Restrict state extraction to the AST node of the component being parsed.
// Map StateFlow/ViewModel to AppStorage/LocalStorage:
"@StorageLink('${m.groupValues[1]}') ${m.groupValues[1]}: any = null"
```

### 3. Padding Modifier Positional Argument Parsing
**Current Issue:**
The `resolvePadding` function in `ArkUIGenerator.kt` only parses named arguments (`top = 8.dp`) or a single positional argument (`16.dp`). If a developer uses `padding(16.dp, 8.dp)` (horizontal, vertical), it falls back to a single generic padding or fails gracefully, leading to incorrect UI mapping.

**Proposed Fix:**
Improve the parsing logic to support multiple positional arguments and map them to `{ left, right, top, bottom }` in ArkUI.
```kotlin
// Proposed Fix in ArkUIGenerator.kt
val positional = args.split(",").filter { !it.contains("=") }.map { dpNum(it.trim()) }
if (positional.size == 2) {
    ".padding({ left: ${positional[0]}, right: ${positional[0]}, top: ${positional[1]}, bottom: ${positional[1]} })"
} else if (positional.size == 4) {
    ".padding({ left: ${positional[0]}, top: ${positional[1]}, right: ${positional[2]}, bottom: ${positional[3]} })"
}
```

---

## Task 2: Feature Engineering & Global Roadmap

To position `compose-to-arkui` as an essential tool for global developers migrating to HarmonyOS, the following features should be prioritized:

### 1. Advanced Layout Support (ConstraintLayout & Nested Scroll)
**Value Proposition:** Complex Android UIs rely heavily on `ConstraintLayout` to flatten view hierarchies. Without this, conversion requires tedious manual rewrites.
*   **Feature:** Implement a two-pass parser for `ConstraintLayout`. Map `createRefs()` to ArkUI's `RelativeContainer`, translating modifiers like `constrainAs` and `top.linkTo(parent.top)` to ArkUI's `alignRules`.
*   **Nested Scrolling:** Map Compose's `nestedScroll` modifiers to ArkUI's `Scroll` component with `NestedScrollMode` configurations to maintain fluid scrolling experiences.

### 2. Comprehensive Modifier Mapping System
**Value Proposition:** Hardcoding modifier translations in Kotlin limits extensibility. Modifiers form the core of Compose UI styling.
*   **Feature:** Expand `modifiers.yaml` to support a full AST-based template engine (like FreeMarker or Velocity). This allows developers to define mappings for complex chained modifiers like `Modifier.graphicsLayer { ... }` or `Modifier.onGloballyPositioned` without needing to recompile the transpiler.

### 3. CLI & Dev-Experience (IDE Plugin Integration)
**Value Proposition:** Offline batch conversion is great, but developers need real-time feedback during migration.
*   **Feature:** Create an IntelliJ/Android Studio plugin running the transpiler as a background Language Server Protocol (LSP) or inspection tool. It can provide a split-pane "Live Preview" showing the ArkUI `.ets` output side-by-side with the `.kt` source, updating on every keystroke.

### 4. Automated Resource Management Migration
**Value Proposition:** UI components are useless without their underlying assets (strings, colors, drawables).
*   **Feature:** Build a `ResourceMigrator` module.
    *   Parse `res/values/strings.xml` → `base/element/string.json`.
    *   Parse `res/drawable/*.xml` (VectorDrawables) → Convert SVG paths to ArkUI `Path()` components or standard SVGs.
    *   Map Compose `stringResource(R.string.app_name)` to ArkUI `$r('app.string.app_name')`.

### 5. Custom Component Support via External Configuration
**Value Proposition:** Enterprise apps use internal Design Systems (e.g., `CompanyButton`). Hardcoding these requires forking the transpiler.
*   **Feature:** Allow the CLI to accept an external `--config mapping.json` (or `.yaml`) flag. Developers can define mappings for their proprietary design system components directly into ArkUI custom components, supporting custom prop transformations and wrapping logic without modifying the transpiler's core source code.

---

### Conclusion
By fixing parameter passing in event loops and scoping state securely, `compose-to-arkui` will achieve significantly higher structural accuracy. Following the roadmap to include IDE plugins and layout extensions will solidify its place as a robust, globally scalable migration tool for HarmonyOS developers.