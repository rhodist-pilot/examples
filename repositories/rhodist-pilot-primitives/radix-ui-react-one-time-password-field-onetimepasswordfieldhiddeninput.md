---
name: OneTimePasswordFieldHiddenInput
repository: rhodist-pilot/primitives
source: packages/react/one-time-password-field/src/one-time-password-field.tsx
framework: React
written or installed: written
owner: none
score: 65.45
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - few todos
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - visual regression baseline
very similar components: none
component version: 0.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# OneTimePasswordFieldHiddenInput

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title OneTimePasswordFieldHiddenInput
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["OneTimePasswordFieldHiddenInput"]{0.6667, 1.0000, 0.8000, 0.1429, 0.8000, 0.5000, 0.5583, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeOneTimePasswordField. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 12 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Complexity.** One function has 59 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Unfinished work.** The code contains 4 notes about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **File size.** The component is 750 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `one-time-password-field.tsx:476`: The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users.

#### Accessibility

- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title OneTimePasswordFieldHiddenInput
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    OneTimePasswordFieldHiddenInput: [0.93, 0.50] radius: 8, color: #1a7f37
    SliderBubbleInput: [0.15, 0.61]
    PasswordToggleFieldInput: [0.13, 0.66]
    SelectBubbleInput: [0.11, 0.60]
    NzSelectSearch: [0.10, 0.55]
    Home · playground-react: [0.10, 0.13]
    Home · playground-react: [0.10, 0.13]
    Home · playground-react: [0.10, 0.13]
    NzCronExpressionInput: [0.10, 0.54]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SliderBubbleInput](radix-ui-react-slider-sliderbubbleinput.md) | @radix-ui/react-slider | React | 71.9 | Both can work in a form and hold a value. | Only this one can suggest entries and be read-only. Only SliderBubbleInput has a text field that can change a value. Not found in this one: what it is for. |
| [PasswordToggleFieldInput](radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) | @radix-ui/react-password-toggle-field | React | 74.9 | Both can suggest entries and hold a value. | Only this one can be read-only and work in a form. Only PasswordToggleFieldInput has a text field that can react to focus and change a value. Not found in this one: what it is for. |
| [SelectBubbleInput](radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both can suggest entries, work in a form and hold a value. | Only this one can be read-only. Only SelectBubbleInput has a combo box that can be hidden, be required and take focus. Not found in this one: what it is for. Not found in SelectBubbleInput: what it is made of. |
| [NzSelectSearch](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzselectsearch.md) | ng-zorro-antd | Angular | 68.3 | Both can suggest entries and hold a value. | Only this one can be read-only and work in a form. Only NzSelectSearch has a text field that can take focus when shown, be disabled and change a value. Not found in this one: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) | playground-react | React | 43.3 | Both can be read-only and hold a value. | Only this one can suggest entries and work in a form. Only Home · playground-react can appear elsewhere on the page and change a value, and has text that can show content. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md) | playground-react | React | 43.3 | Both can be read-only and hold a value. | Only this one can suggest entries and work in a form. Only Home · playground-react can appear elsewhere on the page and change a value, and has text that can show content. Not found in either: what it is for. |
| [Home · playground-react](../rhodist-pilot-headlessui/playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) | playground-react | React | 43.3 | Both can be read-only and hold a value. | Only this one can suggest entries and work in a form. Only Home · playground-react can appear elsewhere on the page and change a value, and has text that can show content. Not found in either: what it is for. |
| [NzCronExpressionInput](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzcronexpressioninput.md) | ng-zorro-antd | Angular | 67.7 | Both can work in a form and hold a value. | Only this one can suggest entries and be read-only. Only NzCronExpressionInput has a text field that can react to focus, be disabled and change a value. Not found in this one: what it is for. |
