---
name: CollapseTransition
repository: rhodist-pilot/naive-ui
source: src/collapse-transition/src/CollapseTransition.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 67.59
findings:
  - component description
  - composed content
  - deprecation hygiene
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - style overrides
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# CollapseTransition

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapseTransition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CollapseTransition"]{1.0000, 0.8333, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 1.0000, 0.3750, 0.6667, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: show, appear, displayDirective, collapsed. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 100.9 KB of code from outside its repository, most of it from lodash-es, seemly, css-render. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 24392 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: collapsed. _Effort: small._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: displayDirective, collapsed. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NFadeInExpandTransition"] --> c["CollapseTransition"]
```

## Similarity

```mermaid
quadrantChart
    title CollapseTransition
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapseTransition: [0.93, 0.50] radius: 8, color: #1a7f37
    Error: [0.28, 0.41]
    Head: [0.28, 0.40]
    ModeWatcher: [0.28, 0.63]
    ModeWatcherLite: [0.28, 0.62]
    CollapseItemContent: [0.25, 0.53]
    SlotMachine: [0.25, 0.55]
    FadeInExpandTransition: [0.20, 0.52]
    Document: [0.20, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Error](../vercel-next-js/next-error.md) | next | React | 62.3 | Both can work in a form, appear only sometimes and show content. | Not found in either: what it is for. |
| [Head](../vercel-next-js/next-head.md) | next | React | 61.5 | Both can work in a form, appear only sometimes and show content. | Not found in either: what it is for. |
| [ModeWatcher](../svecosystem-mode-watcher/mode-watcher-modewatcher.md) | mode-watcher | Svelte | 75.6 | Both can work in a form and appear only sometimes. | Only this one can show content. Not found in either: what it is for. |
| [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) | mode-watcher | Svelte | 74.5 | Both can work in a form and appear only sometimes. | Only this one can show content. Not found in either: what it is for. |
| [CollapseItemContent](naive-ui-collapseitemcontent.md) | naive-ui | Vue | 69.5 | Both can work in a form, appear only sometimes and show content. | Not found in either: what it is for. |
| [SlotMachine](naive-ui-slotmachine.md) | naive-ui | Vue | 70.4 | Both can work in a form, appear only sometimes and show content. | Not found in this one: what it is for. |
| [FadeInExpandTransition](naive-ui-fadeinexpandtransition.md) | naive-ui | Vue | 68.7 | Both can work in a form and show content. | Only this one can appear only sometimes. Not found in either: what it is for. |
| [Document](../vercel-next-js/next-document.md) | next | React | 59.3 | Both can work in a form, appear only sometimes and show content. | Only Document can show an image or media. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
