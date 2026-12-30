---
name: Callout
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/callout.svelte
framework: Svelte
written or installed: written
owner: none
score: 62.6
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Callout

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Callout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Callout"]{1.0000, 0.6500, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Versioning & Stability. Could not be checked: Internationalization.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, type, class, title. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

#### Performance

- **Bundle size.** The component's code is 216.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 26.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 219.0 KB of code from outside its repository, mostly from tailwind-variants, tailwind-merge, clsx. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Alert.Description"] --> c["Callout"]
  p1["Alert.Root"] --> c
  p2["Alert.Title"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Callout
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Callout: [0.93, 0.50] radius: 8, color: #1a7f37
    Menu: [0.40, 0.25]
    NzSpace: [0.40, 0.59]
    NzTreeNode: [0.40, 0.53]
    Src: [0.40, 0.76]
    WaPopup: [0.40, 0.65]
    NzCodeEditor: [0.36, 0.52]
    NzSpin: [0.36, 0.66]
    AccordionDemoTransitions: [0.36, 0.36]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Menu](../rhodist-pilot-naive-ui/naive-ui-menu.md) | naive-ui | Vue | 47.3 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpace](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzspace.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzTreeNode](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztreenode.md) | ng-zorro-antd | Angular | 64.5 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [Src](../vueuc/vueuc-es-overflow-src-index-src.md) | vueuc | Vue | 77.9 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [WaPopup](../rhodist-pilot-webawesome/awesome-me-webawesome-wapopup.md) | @awesome.me/webawesome | Lit | 71.4 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzCodeEditor](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcodeeditor.md) | ng-zorro-antd | Angular | 63.8 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [NzSpin](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzspin.md) | ng-zorro-antd | Angular | 72.0 | Both can appear only sometimes and show content, and have text and room for content. | Not found in either: what it is for. |
| [AccordionDemoTransitions](docs-accordiondemotransitions.md) | docs | Svelte | 54.1 | Both can appear only sometimes and show content, and have text. | Only this one has room for content. Not found in either: what it is for. |

## What could not be checked

- **Translatable text.** Not checked, because Rhodist could not tell where this component's text comes from. This does not affect the score.
