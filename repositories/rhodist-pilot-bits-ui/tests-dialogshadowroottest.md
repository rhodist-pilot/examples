---
name: DialogShadowRootTest
repository: rhodist-pilot/bits-ui
source: tests/src/tests/dialog/dialog-shadow-root-test.svelte
framework: Svelte
written or installed: written
owner: none
score: 76.46
findings:
  - changelog
  - component description
  - composed content
  - edge case coverage
  - element access
  - input documentation
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# DialogShadowRootTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title DialogShadowRootTest
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogShadowRootTest"]{1.0000, 1.0000, 0.7500, 0.0000, 0.8308, 1.0000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: portalTo. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Internationalization

- **Translatable text.** The component has 5 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Dialog.Close"] --> c["DialogShadowRootTest"]
  p1["Dialog.Content"] --> c
  p2["Dialog.Portal"] --> c
  p3["Dialog.Root"] --> c
  p4["Dialog.Title"] --> c
  p5["Dialog.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title DialogShadowRootTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    DialogShadowRootTest: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogShadowFieldTest: [0.62, 0.46]
    NavigationMenuTest: [0.46, 0.41]
    ComboboxClear: [0.35, 0.72]
    FilterDropdown: [0.31, 0.10]
    NzAlert: [0.29, 0.60]
    NzPageHeader: [0.29, 0.38]
    ComboboxChipRemove: [0.29, 0.68]
    SelectChildTriggerTest: [0.28, 0.49]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DialogShadowFieldTest](tests-dialogshadowfieldtest.md) | tests | Svelte | 74.1 | Both have a button that can take focus. | Not found in either: what it is for. |
| [NavigationMenuTest](tests-navigationmenutest.md) | tests | Svelte | 71.1 | Both have a button that can take focus. | Only this one has a button. Only NavigationMenuTest can appear only sometimes, and has a button in a main and a main. Not found in this one: what it is for. |
| [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) | @base-ui/react | React | 89.5 | Both have a button that can take focus. | Only ComboboxClear can appear only sometimes, and has a button that can show content and be pressed. Not found in this one: what it is for. |
| [FilterDropdown](../rhodist-pilot-ant-design/antd-filterdropdown.md) | antd | React | 52.5 | Both have a button that can take focus. | Only FilterDropdown can appear only sometimes, has a button that can show content, and has text that can show content. Not found in either: what it is for. |
| [NzAlert](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzalert.md) | ng-zorro-antd | Angular | 82.3 | Both have a button that can take focus. | Only NzAlert can appear only sometimes, has a button that can be pressed, and has text that can show content. Not found in either: what it is for. |
| [NzPageHeader](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpageheader.md) | ng-zorro-antd | Angular | 69.5 | Both have a button that can take focus. | Only NzPageHeader can be pressed and appear only sometimes, and has text that can show content. Not found in either: what it is for. |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both have a button that can take focus. | Only ComboboxChipRemove has a button that can respond to keys, show content and be pressed. Not found in this one: what it is for. |
| [SelectChildTriggerTest](tests-selectchildtriggertest.md) | tests | Svelte | 76.0 | Both can take focus, and have a button. | Only this one has a button. Only SelectChildTriggerTest has a button in a main and a main. Not found in this one: what it is for. |
