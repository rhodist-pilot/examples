---
name: NMenuOption
repository: rhodist-pilot/naive-ui
source: src/menu/src/MenuOption.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 72.81
findings:
  - component description
  - composed content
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
rhodist version: source-28849daf2d67
---

# NMenuOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NMenuOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NMenuOption"]{1.0000, 1.0000, 0.9167, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.6667, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: tmNode, disabled, icon, onClick. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 104726 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 247.3 KB of code from outside its repository, most of it from lodash-es, vueuc, @juggle/resize-observer. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 15412 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required input 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: tmNode. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NMenuOptionContent"] --> c["NMenuOption"]
  p1["NTooltip"] --> c
```

## Similarity

```mermaid
quadrantChart
    title NMenuOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NMenuOption: [0.93, 0.50] radius: 8, color: #1a7f37
    BackTop: [0.59, 0.40]
    Step: [0.51, 0.45]
    SortButton: [0.50, 0.29]
    SelectionMenu: [0.50, 0.46]
    MenuOptionContent: [0.50, 0.48]
    PageHeader: [0.49, 0.43]
    Empty: [0.48, 0.40]
    Result: [0.48, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [BackTop](naive-ui-backtop.md) | naive-ui | Vue | 67.0 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one has an icon that can draw a picture. Not found in BackTop: what it is for and what it is made of. |
| [Step](naive-ui-step.md) | naive-ui | Vue | 69.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear elsewhere on the page. Not found in Step: what it is for. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | This one is a menu item and SortButton is text. Only this one can appear elsewhere on the page, and has room for content in a menu item. |
| [SelectionMenu](naive-ui-selectionmenu.md) | naive-ui | Vue | 70.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only SelectionMenu can react to hover, and has text. Not found in SelectionMenu: what it is for. |
| [MenuOptionContent](naive-ui-menuoptioncontent.md) | naive-ui | Vue | 71.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear elsewhere on the page, and has room for content in a menu item. Not found in MenuOptionContent: what it is for. |
| [PageHeader](naive-ui-pageheader.md) | naive-ui | Vue | 68.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear elsewhere on the page. Only PageHeader has room for content. Not found in PageHeader: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear elsewhere on the page, and has room for content in a menu item and a menu item. Only Empty has room for content in text, text and room for content. Not found in Empty: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can appear elsewhere on the page, and has room for content in a menu item and a menu item. Only Result has room for content in text, text and room for content. Not found in Result: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
