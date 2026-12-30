---
name: SelectTrigger
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 74.96
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - few todos
  - form integration
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.4.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# SelectTrigger

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectTrigger
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectTrigger"]{1.0000, 1.0000, 0.9000, 0.0714, 0.8308, 0.5000, 0.5667, 1.0000, 0.5000, 0.5000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: \_\_scopeSelect, disabled. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 20 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 54.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 43 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 1590 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Unfinished work.** The code contains 1 note about unfinished work (TODO, FIXME or HACK). Finish the work, or move the notes to your issue tracker. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 5 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `select.tsx:456`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:456`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1235`: Using a spread operator here creates a new object unnecessarily.
  - `select.tsx:1547`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1547`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["PopperPrimitive.Anchor"] --> c["SelectTrigger"]
  p1["Primitive.button"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SelectTrigger
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectTrigger · radix-ui/react-select: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxInput: [0.62, 0.52]
    SelectTrigger · bits-ui: [0.60, 0.33]
    SelectTrigger · base-ui/react: [0.56, 0.61]
    CommandInput: [0.53, 0.41]
    SelectBubbleInput: [0.51, 0.44]
    Select.Items: [0.47, 0.52]
    Dropdown: [0.38, 0.56]
    ComboboxVirtualized: [0.36, 0.17]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxInput](../rhodist-pilot-headlessui/headlessui-vue-comboboxinput.md) | @headlessui/vue | Vue | 76.1 | Both are combo boxes. Both have a combo box that can respond to keys, suggest entries, control another part and be disabled. | Only this one can appear elsewhere on the page, and has a combo box that can be pressed and be required. Only ComboboxInput has a combo box that can track an active item, react to focus and take focus. |
| [SelectTrigger · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selecttrigger.md) | bits-ui | Svelte | 64.6 | Both are combo boxes. Both have a combo box that can be pressed, respond to keys, control another part and be disabled. | Only this one can appear elsewhere on the page, and has a combo box that can be required and suggest entries. Only SelectTrigger · bits-ui has a combo box that can open a popup and track an active item, and has room for content in a combo box. |
| [SelectTrigger · @base-ui/react](../mui-base-ui/base-ui-react-selecttrigger.md) | @base-ui/react | React | 81.6 | Both are combo boxes. Both have a combo box that can be pressed, be required, control another part and show content. | Only this one has a combo box that can respond to keys, suggest entries and be disabled. Only SelectTrigger · @base-ui/react has a combo box that can be read-only, open a popup and react to focus. |
| [CommandInput](../rhodist-pilot-bits-ui/bits-ui-commandinput.md) | bits-ui | Svelte | 69.6 | Both are combo boxes. Both have a combo box that can suggest entries, control another part, open and close and change a value. | Only this one has a combo box that can be pressed, be required and respond to keys. Only CommandInput has a combo box that can track an active item and carry a label, and has room for content. |
| [SelectBubbleInput](radix-ui-react-select-selectbubbleinput.md) | @radix-ui/react-select | React | 71.4 | Both are combo boxes. Both have a combo box that can be required, suggest entries, be disabled and show content. | Only this one has a combo box that can be pressed, respond to keys and control another part. Only SelectBubbleInput has a combo box that can be hidden and work in a form, and has an option that can hold a value. Not found in SelectBubbleInput: what it is made of. |
| [Select.Items](../rhodist-pilot-spark-web/spark-ui-components-select-items.md) | @spark-ui/components | React | 76.4 | Both are combo boxes. Both have a combo box that can be required, be disabled, show content and change a value. | Only this one has a combo box that can be pressed, respond to keys and suggest entries. Only Select.Items has a combo box that can work in a form and carry a label, and has room for content in a combo box. |
| [Dropdown](../rhodist-pilot-spark-android/spark-com-adevinta-spark-components-textfields-addonscope-bfc770eb-dropdown.md) | spark | Jetpack Compose | 78.6 | Both are combo boxes. Both can be pressed, and have a combo box that can open and close, change a value and hold a value. | Only this one has a combo box that can be required, respond to keys and suggest entries. Only Dropdown has a menu that can open and close and show content, and has a menu in a combo box. |
| [ComboboxVirtualized](../rhodist-pilot-headlessui/playground-vue-comboboxvirtualized.md) | playground-vue | Vue | 55.3 | Both are combo boxes. Both have a combo box that can respond to keys, suggest entries, control another part and be disabled. | Only this one can appear elsewhere on the page, and has a combo box that can be required. Only ComboboxVirtualized has an option that can hold a value, and has a combo box that can track an active item and react to focus. |
