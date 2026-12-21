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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, id, tabIndex. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. _Effort: medium._

#### Code Quality

- **File size.** The component is 576 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Complexity.** The most complex function has a cyclomatic complexity of 19. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `tabs.tsx:299`: React Hook useMemo has missing dependencies: 'change', 'registerTab', and 'registerPanel'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 40825 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 55.3 KB of code from outside its repository, most of it from @react-aria/interactions, @react-aria/utils, @react-aria/focus. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 6797 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
