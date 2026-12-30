---
name: CollapseItemContent
repository: rhodist-pilot/naive-ui
source: src/collapse/src/CollapseItemContent.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 69.45
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# CollapseItemContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapseItemContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CollapseItemContent"]{1.0000, 0.8667, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: displayDirective, show, clsPrefix. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.4 KB of code from outside its repository, mostly from vooks. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: displayDirective. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: displayDirective. Add a type to each one. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NFadeInExpandTransition"] --> c["CollapseItemContent"]
  c --> u0["CollapseItem"]
```

**Components built on CollapseItemContent**

- [CollapseItem](naive-ui-collapseitem.md)

## Similarity

```mermaid
quadrantChart
    title CollapseItemContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapseItemContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Head: [0.33, 0.37]
    Error: [0.28, 0.44]
    ModeWatcher: [0.28, 0.60]
    ModeWatcherLite: [0.28, 0.58]
    CollapseTransition: [0.25, 0.47]
    SlotMachine: [0.25, 0.52]
    Document: [0.24, 0.33]
    FadeInExpandTransition: [0.20, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Head](../vercel-next-js/next-head.md) | next | React | 61.5 | Both can work in a form, appear only sometimes and show content, and have room for content. | Not found in either: what it is for. |
| [Error](../vercel-next-js/next-error.md) | next | React | 66.0 | Both can work in a form, appear only sometimes and show content. | Not found in either: what it is for. |
| [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) | mode-watcher | Svelte | 75.6 | Both can work in a form and appear only sometimes. | Only this one can show content. Not found in either: what it is for. |
| [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) | mode-watcher | Svelte | 74.5 | Both can work in a form and appear only sometimes. | Only this one can show content. Not found in either: what it is for. |
| [CollapseTransition](naive-ui-collapsetransition.md) | naive-ui | Vue | 67.6 | Both can work in a form, appear only sometimes and show content. | Not found in either: what it is for. |
| [SlotMachine](naive-ui-slotmachine.md) | naive-ui | Vue | 70.4 | Both can work in a form, appear only sometimes and show content. | Only this one has room for content. Not found in this one: what it is for. |
| [Document](../vercel-next-js/next-document.md) | next | React | 59.3 | Both can work in a form, appear only sometimes and show content, and have room for content. | Only Document can show an image or media. Not found in either: what it is for. |
| [FadeInExpandTransition](naive-ui-fadeinexpandtransition.md) | naive-ui | Vue | 68.7 | Both can work in a form and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
