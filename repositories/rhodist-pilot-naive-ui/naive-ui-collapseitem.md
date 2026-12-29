---
name: CollapseItem
repository: rhodist-pilot/naive-ui
source: src/collapse/src/CollapseItem.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 65.41
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CollapseItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CollapseItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["CollapseItem"]{1.0000, 0.7000, 0.2143, 0.0000, 0.5000, 0.9875, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: title, name, disabled, displayDirective. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 40.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 103.1 KB of code from outside its repository, mostly from lodash-es, seemly, css-render. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: name, displayDirective. Add a type to each one. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 11 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ArrowLeftIcon"] --> c["CollapseItem"]
  p1["ArrowRightIcon"] --> c
  p2["NBaseIcon"] --> c
  p3["NCollapseItemContent"] --> c
  c --> u0["ThemeEditor"]
```

**Components built on CollapseItem**

- [ThemeEditor](naive-ui-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title CollapseItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CollapseItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Alert: [0.49, 0.55]
    SortButton: [0.48, 0.41]
    Empty: [0.47, 0.53]
    Result: [0.47, 0.54]
    MenuOptionContent: [0.46, 0.60]
    Circle: [0.46, 0.58]
    Step: [0.46, 0.57]
    PageHeader: [0.46, 0.55]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Alert](naive-ui-alert.md) | naive-ui | Vue | 68.5 | Both can work in a form, and have text that can be disabled, carry a label and be pressed. | Only this one has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [SortButton](naive-ui-sortbutton.md) | naive-ui | Vue | 60.1 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form, and has room for content. Not found in this one: what it is for. |
| [Empty](naive-ui-src-empty-src-empty-empty.md) | naive-ui | Vue | 66.9 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form, has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [Result](naive-ui-result.md) | naive-ui | Vue | 67.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form, has an icon that can draw a picture, and has an icon in text. Not found in either: what it is for. |
| [MenuOptionContent](naive-ui-menuoptioncontent.md) | naive-ui | Vue | 71.4 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Not found in either: what it is for. |
| [Circle](naive-ui-circle.md) | naive-ui | Vue | 70.2 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form, and has an icon in text. Not found in either: what it is for. |
| [Step](naive-ui-step.md) | naive-ui | Vue | 69.6 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Not found in either: what it is for. |
| [PageHeader](naive-ui-pageheader.md) | naive-ui | Vue | 68.3 | Both have text that can be disabled, carry a label, be pressed and be hidden. | Only this one can work in a form. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
