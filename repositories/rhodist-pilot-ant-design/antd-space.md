---
name: Space
repository: rhodist-pilot/ant-design
source: components/space/index.tsx
framework: React
written or installed: written
owner: none
score: 77.77
findings:
  - accessibility tests
  - component description
  - edge case coverage
  - empty state handling
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - pluralization
  - simple functions
very similar components: none
component version: 6.7.2
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Space

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Space
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Space"]{1.0000, 0.7024, 0.7458, 0.5400, 0.5000, 0.9375, 1.0000, 0.8000, 0.1000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 12 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 83.1 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.6 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 308.5 KB of code from outside its repository, mostly from @rc-component/trigger, @ant-design/cssinjs, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: split (slot), separator (slot). Rename them to match. _Effort: large._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, style. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 15 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Item"] --> c["Space"]
  p1["SpaceContextProvider"] --> c
  c --> u0["ThemeEditor"]
```

**Components built on Space**

- [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md)

## Similarity

```mermaid
quadrantChart
    title Space
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Space: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxInput: [0.56, 0.46]
    Combobox.LeadingIcon: [0.56, 0.55]
    Dropdown.LeadingIcon: [0.56, 0.54]
    FormItem: [0.56, 0.23]
    FormItemCol: [0.56, 0.40]
    FormItemGridItem: [0.56, 0.40]
    FormItemRow: [0.56, 0.40]
    Icon: [0.56, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxInput](../rhodist-pilot-spark-web/spark-ui-components-checkboxinput.md) | @spark-ui/components | React | 75.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Combobox.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-combobox-leadingicon.md) | @spark-ui/components | React | 81.0 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Dropdown.LeadingIcon](../rhodist-pilot-spark-web/spark-ui-components-dropdown-leadingicon.md) | @spark-ui/components | React | 80.4 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItem](../rhodist-pilot-naive-ui/naive-ui-formitem.md) | naive-ui | Vue | 61.3 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemCol](../rhodist-pilot-naive-ui/naive-ui-formitemcol.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemGridItem](../rhodist-pilot-naive-ui/naive-ui-formitemgriditem.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [FormItemRow](../rhodist-pilot-naive-ui/naive-ui-formitemrow.md) | naive-ui | Vue | 71.5 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |
| [Icon](../rhodist-pilot-spark-web/spark-ui-components-icon.md) | @spark-ui/components | React | 79.7 | Both can appear only sometimes, have text that can show content, and have room for content. | Not found in either: what it is for. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
