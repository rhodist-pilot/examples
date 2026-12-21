---
name: ModeWatcherLite
repository: svecosystem/mode-watcher
source: dist/components/mode-watcher-lite.svelte
framework: Svelte
written or installed: installed
owner: none
score: 74.54
findings:
  - component description
  - composed content
  - element access
  - input documentation
  - style overrides
  - tree shakability
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ModeWatcherLite

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ModeWatcherLite
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Composition & Integration"], a7["Security"]
  curve c["ModeWatcherLite"]{1.0000, 0.7500, 0.0000, 0.6667, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: themeColors. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ModeWatcherLite"] --> u0["ModeWatcher"]
```

**Components built on ModeWatcherLite**

- [ModeWatcher](mode-watcher-modewatcher.md)

## Similarity

```mermaid
quadrantChart
    title ModeWatcherLite
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ModeWatcherLite: [0.93, 0.50] radius: 8, color: #1a7f37
    ModeWatcher: [0.32, 0.52]
    Head: [0.32, 0.28]
    CollapseItemContent: [0.28, 0.42]
    CollapseTransition: [0.28, 0.38]
    SlotMachine: [0.23, 0.43]
    Error: [0.22, 0.30]
    FadeInExpandTransition: [0.22, 0.40]
    Document: [0.21, 0.25]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ModeWatcher](mode-watcher-modewatcher.md) | mode-watcher | Svelte | 75.6 | Both can work in a form and appear only sometimes. | Not found in either: what it is for. |
| [Head](../vercel-next-js/next-head.md) | next | React | 61.5 | Both can work in a form and appear only sometimes. | Only Head can show content. Not found in either: what it is for. |
| [CollapseItemContent](../rhodist-pilot-naive-ui/naive-ui-collapseitemcontent.md) | naive-ui | Vue | 69.5 | Both can work in a form and appear only sometimes. | Only CollapseItemContent can show content. Not found in either: what it is for. |
| [CollapseTransition](../rhodist-pilot-naive-ui/naive-ui-collapsetransition.md) | naive-ui | Vue | 67.6 | Both can work in a form and appear only sometimes. | Only CollapseTransition can show content. Not found in either: what it is for. |
| [SlotMachine](../rhodist-pilot-naive-ui/naive-ui-slotmachine.md) | naive-ui | Vue | 70.4 | Both can work in a form and appear only sometimes. | Only SlotMachine has text that can show content. Not found in this one: what it is for. |
| [Error](../vercel-next-js/next-error.md) | next | React | 62.3 | Both can work in a form and appear only sometimes. | Only Error has a heading that can show content. Not found in either: what it is for. |
| [FadeInExpandTransition](../rhodist-pilot-naive-ui/naive-ui-fadeinexpandtransition.md) | naive-ui | Vue | 68.7 | Both can work in a form. | Only this one can appear only sometimes. Only FadeInExpandTransition can show content. Not found in either: what it is for. |
| [Document](../vercel-next-js/next-document.md) | next | React | 59.3 | Both can work in a form and appear only sometimes. | Only Document can show an image or media and show content. Not found in either: what it is for. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
