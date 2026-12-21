---
name: FloatingProvider
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/internal/floating.tsx
framework: React
written or installed: written
owner: none
score: 67.19
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - few todos
  - input documentation
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - style overrides
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# FloatingProvider

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title FloatingProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["FloatingProvider"]{1.0000, 0.8333, 0.0714, 0.0000, 0.8572, 0.7950, 1.0000, 1.0000, 1.0000, 0.2500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, enabled. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 22. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the 2 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **File size.** The component is 378 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `floating.tsx:137`: React Hook useMemo has a missing dependency: 'placement'
  - `floating.tsx:139`: React Hook useMemo has a complex expression in the dependency array.
  - `floating.tsx:139`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
  - `floating.tsx:513`: React Hook useMemo has a missing dependency: 'computeValue'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 242.6 KB of code from outside its repository, most of it from @floating-ui/react, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 16939 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["FloatingContext.Provider"] --> c["FloatingProvider"]
  p1["PlacementContext.Provider"] --> c
  c --> u0["Combobox"]
  c --> u1["Listbox"]
  c --> u2["Menu"]
  c --> u3["Popover"]
  c --> u4["Tooltip"]
```

**Components built on FloatingProvider**

- [Combobox](headlessui-react-combobox.md)
- [Listbox](headlessui-react-listbox.md)
- [Menu](headlessui-react-menu.md)
- [Popover](headlessui-react-popover.md)
- [Tooltip](headlessui-react-tooltip.md)

## Similarity

```mermaid
quadrantChart
    title FloatingProvider
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    FloatingProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.59]
    Affix: [0.14, 0.47]
    Ai: [0.14, 0.83]
    AlertDescription: [0.14, 0.30]
    AlertDialog: [0.14, 0.56]
    AlertDialog.Body: [0.14, 0.69]
    AlertDialogProvider: [0.14, 0.78]
    AnimatedButtons: [0.14, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
