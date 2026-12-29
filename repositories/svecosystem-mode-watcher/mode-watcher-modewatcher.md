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
rhodist version: source-104857db1256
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

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Dependency weight.** The component brings in 54.4 KB of code from outside its repository, mostly from runed, svelte-toolbelt, esm-env. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 17.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **On/off inputs.** Some on/off inputs look like one choice split into several: disableTransitions / disableHeadScriptInjection. Combine them into a single input that lists the options. _Effort: large._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 4 errors. Fix each one. This does not affect the score. _Effort: medium._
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

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
