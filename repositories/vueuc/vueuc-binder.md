---
name: Binder
repository: vueuc
source: es/binder/src/Binder.js
framework: Vue
written or installed: installed
author: 07akioni
score: 76.96
findings:
  - component description
  - composed content
  - element access
  - few runtime dependencies
  - input documentation
  - simple functions
  - ssr compatibility
very similar components: none
component version: 0.4.66
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# Binder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Binder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Resilience & Error Handling"], a7["Composition & Integration"], a8["Security"]
  curve c["Binder"]{1.0000, 0.8333, 0.0000, 0.7143, 0.9125, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: syncTargetWithParent, syncTarget. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 13.1 KB of code from outside its repository, most of it from evtd, seemly. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 17. Extract conditions into named helpers, or decompose the function. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["Binder"] --> u0["AutoComplete"]
  c --> u1["Cascader"]
  c --> u2["ColorPicker"]
  c --> u3["DatePicker"]
  c --> u4["DropdownOption"]
  c --> u5["Mention"]
  c --> u6["PanelHeader"]
  c --> u7["Popover"]
  c --> u8["Select"]
  c --> u9["Slider"]
  c --> u10["2 more"]
```

**Components built on Binder**

- [AutoComplete](../rhodist-pilot-naive-ui/naive-ui-autocomplete.md)
- [Cascader](../rhodist-pilot-naive-ui/naive-ui-cascader.md)
- [ColorPicker](../rhodist-pilot-naive-ui/naive-ui-colorpicker.md)
- [DatePicker](../rhodist-pilot-naive-ui/naive-ui-datepicker.md)
- [DropdownOption](../rhodist-pilot-naive-ui/naive-ui-dropdownoption.md)
- [Mention](../rhodist-pilot-naive-ui/naive-ui-mention.md)
- [PanelHeader](../rhodist-pilot-naive-ui/naive-ui-panelheader.md)
- [Popover](../rhodist-pilot-naive-ui/naive-ui-popover.md)
- [Select](../rhodist-pilot-naive-ui/naive-ui-select.md)
- [Slider](../rhodist-pilot-naive-ui/naive-ui-slider.md)

<details>
<summary>2 more</summary>

- [TimePicker](../rhodist-pilot-naive-ui/naive-ui-timepicker.md)
- [TreeSelect](../rhodist-pilot-naive-ui/naive-ui-treeselect.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Binder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Binder: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.28]
    A · naive-ui: [0.03, 0.42]
    A11yAccordion: [0.03, 0.21]
    A11yAlertDialog: [0.03, 0.21]
    A11yAvatar: [0.03, 0.16]
    A11yBadge: [0.03, 0.21]
    A11yBreadcrumb: [0.03, 0.21]
    A11yButton: [0.03, 0.21]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A · docs](../rhodist-pilot-bits-ui/docs-a.md) | docs | Svelte | 63.6 | — | Only A · docs has a link that can open somewhere else, show content and go somewhere. Not found in this one: what it is for and what it is made of. |
| [A · naive-ui](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | — | Only A · naive-ui can show content. Not found in this one: what it is for and what it is made of. Not found in A · naive-ui: what it is for. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | — | Only A11yAccordion has a region that can carry a label, and has a button that can control another part and open and close. Not found in this one: what it is for and what it is made of. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | — | Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yAvatar](../rhodist-pilot-spark-web/spark-a11yavatar.md) | spark | React | 56.8 | — | Only A11yAvatar has a status that can carry a label and show content, and has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yBadge](../rhodist-pilot-spark-web/spark-a11ybadge.md) | spark | React | 59.7 | — | Only A11yBadge has a status that can carry a label and show content, and has a button that can announce changes. Not found in this one: what it is for and what it is made of. |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | — | Only A11yBreadcrumb has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | — | Only A11yButton has a button that can announce changes, show that it is busy and be disabled. Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
