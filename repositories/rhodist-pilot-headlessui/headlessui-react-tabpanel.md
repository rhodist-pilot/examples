---
name: TabPanel
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/tabs/tabs.tsx
framework: React
written or installed: written
owner: none
score: 78.87
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-104857db1256
---

# TabPanel

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabPanel"]{1.0000, 1.0000, 0.8750, 0.0714, 0.7400, 0.8572, 0.7942, 1.0000, 0.4000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, children, refName, id, tabIndex. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **File size.** The component is 576 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Complexity.** One function has 19 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `tabs.tsx:299`: React Hook useMemo has missing dependencies: 'change', 'registerTab', and 'registerPanel'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 40.8 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 55.3 KB of code from outside its repository, mostly from @react-aria/interactions, @react-aria/utils, @react-aria/focus. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 6.8 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Hidden"] --> c["TabPanel"]
```

## Similarity

```mermaid
quadrantChart
    title TabPanel
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabPanel · headlessui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    TabPanel · acme/react: [0.33, 0.22]
    TabPanel · fixture/feature-vue-compound: [0.27, 0.74]
    Card · spark: [0.21, 0.71]
    Card · spark: [0.21, 0.70]
    ColorInput: [0.21, 0.28]
    ColorPicker: [0.21, 0.57]
    DropdownMenuItem: [0.21, 0.69]
    FilterSearch: [0.21, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabPanel · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tabpanel.md) | @acme/react | React | 62.1 | Both can appear only sometimes, and have a tab panel that can show content. | Only TabPanel · @acme/react has a tab panel that can carry a label. Not found in this one: what it is for and what it is made of. |
| [TabPanel · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tabpanel.md) | @fixture/feature-vue-compound | Vue | 93.4 | Both have a tab panel that can show content. | Only this one can appear only sometimes. Only TabPanel · @fixture/feature-vue-compound has a tab panel that can be hidden. Not found in this one: what it is for and what it is made of. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-card.md) | spark | Jetpack Compose | 91.8 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Card · spark: what it is for. |
| [Card · spark](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-card.md) | spark | Jetpack Compose | 90.9 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Card · spark: what it is for. |
| [ColorInput](../rhodist-pilot-ant-design/antd-colorinput.md) | antd | React | 65.9 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ColorInput: what it is for. |
| [ColorPicker](../react-component-color-picker/rc-component-color-picker-colorpicker.md) | @rc-component/color-picker | React | 83.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in ColorPicker: what it is for. |
| [DropdownMenuItem](../rhodist-pilot-spark-android/spark-dropdownmenuitem.md) | spark | Jetpack Compose | 90.0 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in DropdownMenuItem: what it is for. |
| [FilterSearch](../rhodist-pilot-ant-design/antd-filtersearch.md) | antd | React | 68.5 | Both can appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in FilterSearch: what it is for. |
