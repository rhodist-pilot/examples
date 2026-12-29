---
name: DropdownOption
repository: rhodist-pilot/naive-ui
source: src/dropdown/src/DropdownOption.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 63.26
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - required input defaults
  - simple functions
  - small files
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DropdownOption

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DropdownOption
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["DropdownOption"]{1.0000, 0.6833, 0.2143, 0.0000, 0.5000, 0.7845, 1.0000, 0.5000, 0.7500, 1.0000, 1.0000}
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
- **Input documentation.** Undocumented inputs: clsPrefix, tmNode, parentKey, placement, props, scrollable. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 96.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 14.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 246.8 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: tmNode. Show a fallback when one is missing, or declare its type. _Effort: medium._
- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tmNode, parentKey, placement, props. Add a type to each one. _Effort: medium._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### Code Quality

- **Complexity.** One function has 24 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 386 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ChevronRightIcon"] --> c["DropdownOption"]
  p1["NDropdownMenu"] --> c
  p2["NIcon"] --> c
  p3["VBinder"] --> c
  p4["VFollower"] --> c
  p5["VTarget"] --> c
  c --> u0["DropdownMenu"]
```

**Components built on DropdownOption**

- [DropdownMenu](naive-ui-dropdownmenu.md)

## Similarity

```mermaid
quadrantChart
    title DropdownOption
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DropdownOption: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenu: [0.34, 0.60]
    SelectScrollDownButton: [0.28, 0.60]
    SelectScrollUpButton: [0.28, 0.60]
    BaseAnchor: [0.26, 0.55]
    InfiniteScroll: [0.26, 0.54]
    NotificationContainer: [0.26, 0.50]
    NScrollbar: [0.26, 0.49]
    Scrollbar: [0.26, 0.46]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DropdownMenu](naive-ui-dropdownmenu.md) | naive-ui | Vue | 69.2 | Both can scroll, react to hover, appear elsewhere on the page and be hidden. | Not found in either: what it is for. |
| [SelectScrollDownButton](../rhodist-pilot-primitives/radix-ui-react-select-selectscrolldownbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only this one can scroll, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectScrollDownButton: what it is for and what it is made of. |
| [SelectScrollUpButton](../rhodist-pilot-primitives/radix-ui-react-select-selectscrollupbutton.md) | @radix-ui/react-select | React | 69.0 | Both can react to hover, appear elsewhere on the page, be hidden and be pressed. | Only this one can scroll, and has an icon that can draw a picture. Not found in this one: what it is for. Not found in SelectScrollUpButton: what it is for and what it is made of. |
| [BaseAnchor](naive-ui-baseanchor.md) | naive-ui | Vue | 66.3 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [InfiniteScroll](naive-ui-infinitescroll.md) | naive-ui | Vue | 65.9 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NotificationContainer](naive-ui-notificationcontainer.md) | naive-ui | Vue | 63.1 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [NScrollbar](naive-ui-nscrollbar.md) | naive-ui | Vue | 62.7 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |
| [Scrollbar](naive-ui-scrollbar.md) | naive-ui | Vue | 60.6 | Both can scroll, react to hover, be hidden and be pressed. | Only this one can appear elsewhere on the page, and has an icon that can draw a picture. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
