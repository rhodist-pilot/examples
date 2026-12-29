---
name: A11yCheckbox
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Checkbox.tsx
framework: React
written or installed: written
owner: none
score: 54.61
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# A11yCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yCheckbox
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yCheckbox"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 4 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 35.8 KB of code from outside its repository, mostly from @radix-ui/react-checkbox, @radix-ui/react-presence, @radix-ui/react-use-controllable-state. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Checkbox"] --> c["A11yCheckbox"]
  p1["CheckboxGroup"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxGroup · spark-ui/components: [0.52, 0.97]
    WaCheckboxGroup: [0.50, 0.90]
    A11ySlider: [0.43, 0.63]
    Footer: [0.31, 0.70]
    Combobox.Group: [0.31, 0.93]
    CheckboxGroup · bits-ui: [0.31, 0.71]
    CommandGroupItems: [0.31, 0.66]
    MenuCheckboxGroup: [0.31, 0.70]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxGroup · @spark-ui/components](spark-ui-components-checkboxgroup.md) | @spark-ui/components | React | 83.2 | Both have a group that can carry a description, carry a label and show content. | This one is a region and CheckboxGroup · @spark-ui/components is a group. Only this one has text that can show content, and has a group in a region and text in a group. Only CheckboxGroup · @spark-ui/components has room for content in a group. |
| [WaCheckboxGroup](../rhodist-pilot-webawesome/awesome-me-webawesome-wacheckboxgroup.md) | @awesome.me/webawesome | Lit | 78.5 | Both have a group that can carry a description, carry a label and show content, and have text that can show content. | This one is a region and WaCheckboxGroup is a group. Only this one can appear only sometimes, and has a group in a region and text in a region. Only WaCheckboxGroup has text that can be hidden, and has room for content in a group. |
| [A11ySlider](spark-a11yslider.md) | spark | React | 62.5 | Both are regions. Both have a group that can carry a label and show content, and have a region. | Only this one has a group that can carry a description, and has a group in a region and text in a group. Only A11ySlider can be pressed, and has a form in a region and a group in a form. |
| [Footer](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-footer.md) | ng-zorro-antd | Angular | 66.8 | Both are regions. Both can carry a label and appear only sometimes, have text that can show content, and have text in a region. | Only this one has a group that can carry a description and show content. Only Footer has a link that can open somewhere else, show content and go somewhere. |
| [Combobox.Group](spark-ui-components-combobox-group.md) | @spark-ui/components | React | 80.3 | Both can appear only sometimes, and have a group that can carry a label and show content. | This one is a region and Combobox.Group is a group. Only this one has a group that can carry a description, has text that can show content, and has a group in a region. Only Combobox.Group has room for content in a group. |
| [CheckboxGroup · bits-ui](../rhodist-pilot-bits-ui/bits-ui-checkboxgroup.md) | bits-ui | Svelte | 67.0 | Both can appear only sometimes, and have a group that can carry a label and show content. | This one is a region and CheckboxGroup · bits-ui is a group. Only this one has a group that can carry a description, has text that can show content, and has a group in a region. Only CheckboxGroup · bits-ui has room for content in a group and room for content. |
| [CommandGroupItems](../rhodist-pilot-bits-ui/bits-ui-commandgroupitems.md) | bits-ui | Svelte | 64.5 | Both can appear only sometimes, and have a group that can carry a label and show content. | Only this one has a group that can carry a description, has text that can show content, and has a group in a region. Only CommandGroupItems has room for content in a group, a group and room for content. Not found in CommandGroupItems: what it is for. |
| [MenuCheckboxGroup](../rhodist-pilot-bits-ui/bits-ui-menucheckboxgroup.md) | bits-ui | Svelte | 66.7 | Both can appear only sometimes, and have a group that can carry a label and show content. | This one is a region and MenuCheckboxGroup is a group. Only this one has a group that can carry a description, has text that can show content, and has a group in a region. Only MenuCheckboxGroup has room for content in a group and room for content. |
