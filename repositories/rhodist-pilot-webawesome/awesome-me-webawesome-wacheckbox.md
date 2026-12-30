---
name: WaCheckbox
repository: rhodist-pilot/webawesome
source: packages/webawesome/src/components/checkbox/checkbox.ts
framework: Lit
written or installed: written
author: Web Awesome
score: 74.16
findings:
  - changelog
  - component description
  - edge case coverage
  - error containment
  - few runtime dependencies
  - few todos
  - form integration
  - import hygiene
  - input documentation
  - labels from page
  - loading state handling
  - no known vulnerabilities
  - simple functions
  - ssr compatibility
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 3.15.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# WaCheckbox

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title WaCheckbox
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["WaCheckbox"]{0.8636, 1.0000, 0.9184, 0.2449, 0.8615, 0.1667, 0.8625, 0.5000, 1.0000, 0.5000, 0.5000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 14 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 146.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 28.1 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: title. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Packages the component depends on have known security problems: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). Update or replace them, critical ones first. _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Complexity.** One function has 13 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: hint, title. Add a type to each one. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title WaCheckbox
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    WaCheckbox: [0.93, 0.50] radius: 8, color: #1a7f37
    CheckboxBubbleInput: [0.58, 0.37]
    SwitchBubbleInput: [0.58, 0.38]
    NzCheckbox: [0.50, 0.48]
    CheckboxTrigger: [0.45, 0.39]
    CheckboxRoot: [0.44, 0.63]
    Checkbox: [0.41, 0.46]
    TreeNodeCheckbox: [0.41, 0.41]
    ConfigedCheckbox: [0.38, 0.41]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CheckboxBubbleInput](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md) | @radix-ui/react-checkbox | React | 66.2 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be disabled and hold a value. | Only this one has a checkbox that can carry a description and carry a label, and has text that can show content. Only CheckboxBubbleInput has a checkbox that can be hidden, take focus and change a value. Not found in CheckboxBubbleInput: what it is made of. |
| [SwitchBubbleInput](../rhodist-pilot-primitives/radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be disabled and hold a value. | Only this one has a checkbox that can carry a description and carry a label, and has text that can show content. Only SwitchBubbleInput has a checkbox that can be hidden, take focus and change a value. Not found in SwitchBubbleInput: what it is made of. |
| [NzCheckbox](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcheckbox.md) | ng-zorro-antd | Angular | 73.1 | Both are checkboxes. Both have a checkbox that can work in a form, be disabled and be on or off, and have text that can show content. | Only this one has a checkbox that can carry a description, be required and carry a label. Only NzCheckbox has a checkbox that can take focus when shown and change a value. |
| [CheckboxTrigger](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can be required, be disabled, hold a value and be pressed. | Only this one has a checkbox that can carry a description, work in a form and carry a label. Only CheckboxTrigger has a checkbox that can show content, respond to keys and change a value. |
| [CheckboxRoot](../mui-base-ui/base-ui-react-checkboxroot.md) | @base-ui/react | React | 82.0 | Both are checkboxes. Both have a checkbox that can be required, work in a form, carry a label and be disabled. | Only this one has a checkbox that can carry a description, has text that can show content, and has a checkbox in text. Only CheckboxRoot has a checkbox that can show content, react to focus and be read-only. |
| [Checkbox](../rhodist-pilot-bits-ui/bits-ui-checkbox.md) | bits-ui | Svelte | 71.8 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be disabled and hold a value. | Only this one has a checkbox that can carry a description and carry a label, and has text that can show content. Only Checkbox has a checkbox that can show content and be read-only, and has a text field that can be hidden. |
| [TreeNodeCheckbox](../rhodist-pilot-naive-ui/naive-ui-treenodecheckbox.md) | naive-ui | Vue | 68.9 | Both are checkboxes. Both have a checkbox that can carry a label, be pressed and be on or off, and have text that can show content. | Only this one has a checkbox that can carry a description, be required and work in a form. Only TreeNodeCheckbox has a checkbox that can respond to keys, take focus and change a value. |
| [ConfigedCheckbox](../rhodist-pilot-spark-android/spark-catalog-configedcheckbox.md) | spark-catalog | Jetpack Compose | 68.7 | Both are checkboxes. Both have a checkbox that can be disabled, be pressed and be on or off, and have text that can show content. | Only this one has a checkbox that can carry a description, be required and work in a form. Only ConfigedCheckbox has a checkbox that can be marked invalid and change a value. |
