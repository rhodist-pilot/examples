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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 14 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 146154 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 28099 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: title. _Effort: small._

#### Composition & Integration

- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Dependencies

- **Known vulnerabilities.** Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). _Effort: medium._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, boundary. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Complexity.** The most complex function has a cyclomatic complexity of 13. Extract conditions into named helpers, or decompose the function. _Effort: medium._

#### Accessibility

- **Labels from the page.** Put the label the screen gives the component on the element that carries its role: on the web, pass its attributes there; in Jetpack Compose, apply its Modifier there, or merge the element it is applied to with semantics(mergeDescendants = true); in SwiftUI, don't group that element's container into one accessibility element; in UIKit and Android Views, make the component's own view that element, or override accessibilityLabel or setContentDescription and set it there. Or accept a label and a description as inputs and set them there. _Effort: medium._

#### API Design

- **Typed inputs.** Add types to every public input. Untyped: hint, title. _Effort: medium._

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
