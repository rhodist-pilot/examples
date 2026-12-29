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
rhodist version: source-104857db1256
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

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: tmNode, disabled, icon, onClick. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 104.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 247.3 KB of code from outside its repository, mostly from lodash-es, vueuc, @juggle/resize-observer. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 15.4 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: tmNode. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: tmNode. Add a type to each one. _Effort: medium._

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
