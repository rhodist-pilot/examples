---
name: ModeWatcher
repository: svecosystem/mode-watcher
source: dist/components/mode-watcher.svelte
framework: Svelte
written or installed: installed
owner: none
score: 75.59
findings:
  - boolean input hygiene
  - component description
  - composed content
  - element access
  - empty state handling
  - error containment
  - few inputs
  - input defaults
  - null tolerance
  - pluralization
  - style overrides
  - tree shakability
very similar components: none
component version: 1.1.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ModeWatcher

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ModeWatcher
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ModeWatcher"]{1.0000, 0.7167, 0.5714, 0.6667, 1.0000, 1.0000, 0.0000, 0.4167, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Dependency weight.** The component delivers 54.4 KB of code from outside its repository, most of it from runed, svelte-toolbelt, esm-env. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 17837 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: disableTransitions / disableHeadScriptInjection. _Effort: large._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Code Quality

- **Lint violations.** Fix these 4 errors. This does not affect the score. _Effort: medium._
  - `mode-watcher.svelte:72`: Expected expression to be used
  - `mode-watcher.svelte:73`: Expected expression to be used
  - `mode-watcher.svelte:74`: Expected expression to be used
  - `mode-watcher.svelte:75`: Expected expression to be used

### Impact

```mermaid
flowchart LR
  p0["ModeWatcherFull"] --> c["ModeWatcher"]
  p1["ModeWatcherLite"] --> c
```

## Similarity

```mermaid
quadrantChart
    title ModeWatcher
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ModeWatcher: [0.93, 0.50] radius: 8, color: #1a7f37
    ModeWatcherLite: [0.32, 0.48]
    Head: [0.32, 0.27]
    CollapseItemContent: [0.28, 0.40]
    CollapseTransition: [0.28, 0.37]
    SlotMachine: [0.23, 0.41]
    Error: [0.22, 0.28]
    FadeInExpandTransition: [0.22, 0.39]
    Document: [0.21, 0.23]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ModeWatcherLite](mode-watcher-modewatcherlite.md) | mode-watcher | Svelte | 74.5 | Both can work in a form and appear only sometimes. | Not found in either: what it is for. |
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
