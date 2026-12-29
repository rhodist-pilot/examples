---
name: CheckboxRoot
repository: mui/base-ui
source: checkbox/root/CheckboxRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.02
findings:
  - component description
  - few inputs
  - few runtime dependencies
  - form integration
  - import hygiene
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# CheckboxRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title CheckboxRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["CheckboxRoot"]{0.9286, 1.0000, 0.8111, 0.5414, 0.8572, 0.6658, 1.0000, 0.4737, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 10 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: aria-labelledby. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 66 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 303 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `CheckboxRoot.mjs:42`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `CheckboxRoot.mjs:54`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `CheckboxRoot.mjs:59`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### API Design

- **Input count.** The component takes 19 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 43.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["CheckboxRootContext.Provider"] --> c["CheckboxRoot"]
```

## Similarity

```mermaid
quadrantChart
    title CheckboxRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    CheckboxRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    Checkbox · bits-ui: [0.68, 0.33]
    CheckboxBubbleInput: [0.62, 0.24]
    SwitchBubbleInput: [0.62, 0.25]
    CheckboxTrigger: [0.58, 0.25]
    Tag.CheckableTagGroup: [0.50, 0.45]
    Tag.CheckableTag: [0.50, 0.45]
    BodyCheckbox: [0.47, 0.16]
    Checkbox · naive-ui: [0.47, 0.22]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Checkbox · bits-ui](../rhodist-pilot-bits-ui/bits-ui-checkbox.md) | bits-ui | Svelte | 71.8 | Both are checkboxes. Both have a checkbox that can show content, be read-only, be required and work in a form. | Only this one has a checkbox that can react to focus and carry a label. Only Checkbox · bits-ui has a text field that can be hidden, take focus and change a value. |
| [CheckboxBubbleInput](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxbubbleinput.md) | @radix-ui/react-checkbox | React | 66.2 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only this one has a checkbox that can show content, react to focus and be read-only. Not found in CheckboxBubbleInput: what it is made of. |
| [SwitchBubbleInput](../rhodist-pilot-primitives/radix-ui-react-switch-switchbubbleinput.md) | @radix-ui/react-switch | React | 67.0 | Both are checkboxes. Both have a checkbox that can be required, work in a form, be hidden and be disabled. | Only this one has a checkbox that can show content, react to focus and be read-only. Not found in SwitchBubbleInput: what it is made of. |
| [CheckboxTrigger](../rhodist-pilot-primitives/radix-ui-react-checkbox-checkboxtrigger.md) | @radix-ui/react-checkbox | React | 67.3 | Both are checkboxes. Both have a checkbox that can show content, be required, respond to keys and be disabled. | Only this one has a checkbox that can react to focus, be read-only and work in a form. |
| [Tag.CheckableTagGroup](../rhodist-pilot-ant-design/antd-tag-checkabletaggroup.md) | antd | React | 78.7 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can react to focus, be read-only and be required. Only Tag.CheckableTagGroup has text that can show content, and has text in a checkbox and room for content in text. |
| [Tag.CheckableTag](../rhodist-pilot-ant-design/antd-tag-checkabletag.md) | antd | React | 79.3 | Both are checkboxes. Both have a checkbox that can show content, respond to keys, be disabled and be pressed. | Only this one has a checkbox that can react to focus, be read-only and be required. Only Tag.CheckableTag has text that can show content, and has text in a checkbox and room for content in text. |
| [BodyCheckbox](../rhodist-pilot-naive-ui/naive-ui-bodycheckbox.md) | naive-ui | Vue | 61.4 | Both are checkboxes. Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox that can show content, react to focus and be read-only. Only BodyCheckbox has text that can show content, and has text in a checkbox and room for content in text. |
| [Checkbox · naive-ui](../rhodist-pilot-naive-ui/naive-ui-checkbox.md) | naive-ui | Vue | 65.0 | Both are checkboxes. Both have a checkbox that can carry a label, respond to keys, be pressed and take focus. | Only this one has a checkbox that can show content, react to focus and be read-only. Only Checkbox · naive-ui has text that can show content, and has text in a checkbox and room for content in text. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
