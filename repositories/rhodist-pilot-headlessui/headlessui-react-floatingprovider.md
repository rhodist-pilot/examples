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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, enabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 22 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 2 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 378 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `floating.tsx:137`: React Hook useMemo has a missing dependency: 'placement'
  - `floating.tsx:139`: React Hook useMemo has a complex expression in the dependency array.
  - `floating.tsx:139`: Expected the dependency list to be an array of simple expressions (e.g. `x`, `x.y.z`, `x?.y?.z`)
  - `floating.tsx:513`: React Hook useMemo has a missing dependency: 'computeValue'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 242.6 KB of code from outside its repository, mostly from @floating-ui/react, @floating-ui/core, @floating-ui/dom. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 16.9 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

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
