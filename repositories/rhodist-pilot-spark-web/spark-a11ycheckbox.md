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
rhodist version: source-42e1f44fabbe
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

- **Translatable text.** Wrap the 4 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 35.8 KB of code from outside its repository, most of it from @radix-ui/react-checkbox, @radix-ui/react-presence, @radix-ui/react-use-controllable-state. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
