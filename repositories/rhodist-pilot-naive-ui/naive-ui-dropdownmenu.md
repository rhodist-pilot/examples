---
name: DropdownMenu
repository: rhodist-pilot/naive-ui
source: src/dropdown/src/DropdownMenu.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 69.22
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input defaults
  - input documentation
  - null tolerance
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# DropdownMenu

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownMenu
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DropdownMenu"]{1.0000, 0.8556, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.8000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: scrollable, showArrow, arrowStyle, clsPrefix, tmNodes, parentKey. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 96.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 246.8 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: arrowStyle, tmNodes. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["NDropdownDivider"] --> c["DropdownMenu"]
  p1["NDropdownGroup"] --> c
  p2["NDropdownOption"] --> c
  p3["NDropdownRenderOption"] --> c
  p4["NxScrollbar"] --> c
  c --> u0["DropdownOption"]
```

**Components built on DropdownMenu**

- [DropdownOption](naive-ui-dropdownoption.md)

## Similarity

```mermaid
quadrantChart
    title DropdownMenu
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownOption: [0.34, 0.40]
    SelectScrollDownButton: [0.28, 0.50]
    SelectScrollUpButton: [0.28, 0.50]
    Log: [0.26, 0.45]
    BaseAnchor: [0.26, 0.45]
    InfiniteScroll: [0.26, 0.45]
    NotificationContainer: [0.26, 0.40]
    NScrollbar: [0.26, 0.39]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownOption](naive-ui-dropdownoption.md) | naive-ui | Vue | 63.3 | Both can scroll, react to hover, appear elsewhere on the page and be hidden. | Not found in either: what it is for. |
| [SelectScrollDownButton](../rhodist-pilot-primitives/radix-ui-react-select-selectscrolldownbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only this one can scroll, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectScrollDownButton: what it is for and what it is made of. |
| [SelectScrollUpButton](../rhodist-pilot-primitives/radix-ui-react-select-selectscrollupbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only this one can scroll, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectScrollUpButton: what it is for and what it is made of. |
| [Log](naive-ui-log.md) | naive-ui | Vue | 66.2 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page. Only Log has an image that can carry a label. Not found in either: what it is for. |
| [BaseAnchor](naive-ui-baseanchor.md) | naive-ui | Vue | 66.3 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [InfiniteScroll](naive-ui-infinitescroll.md) | naive-ui | Vue | 65.9 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NotificationContainer](naive-ui-notificationcontainer.md) | naive-ui | Vue | 63.1 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NScrollbar](naive-ui-nscrollbar.md) | naive-ui | Vue | 62.7 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
