---
name: ColorPickerSwatches
repository: rhodist-pilot/naive-ui
source: src/color-picker/src/ColorPickerSwatches.tsx
framework: Vue
written or installed: written
author: 07akioni
score: 58.66
findings:
  - component description
  - composed content
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - ssr compatibility
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components: none
component version: 2.45.3
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ColorPickerSwatches

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ColorPickerSwatches
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ColorPickerSwatches"]{1.0000, 0.7000, 0.2143, 0.0000, 0.5000, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization. Could not be checked: Accessibility.

### Findings

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: mode, swatches, onUpdateColor. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: clsPrefix, mode, swatches, onUpdateColor. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 16.1 KB of code from outside its repository, mostly from seemly. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: mode, swatches, onUpdateColor. Add a type to each one. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `ColorPickerSwatches.tsx:112`: `tabIndex` should only be declared on interactive elements.

## Similarity

```mermaid
quadrantChart
    title ColorPickerSwatches
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ColorPickerSwatches: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxChipRemove: [0.25, 0.97]
    SliderThumb: [0.23, 0.63]
    TableBodyRowRenderer: [0.23, 0.39]
    CollapsePanel: [0.22, 0.70]
    DialogClose: [0.21, 0.63]
    ToolbarButton: [0.21, 0.71]
    PopoverClose: [0.21, 0.62]
    RovingFocusGroupItem: [0.20, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md) | @base-ui/react | React | 87.2 | Both can respond to keys, take focus and be pressed. | Only this one can appear only sometimes. Only ComboboxChipRemove has a button that can show content. Not found in this one: what it is for. |
| [SliderThumb](../rhodist-pilot-bits-ui/bits-ui-sliderthumb.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus and appear only sometimes. | Only this one can be pressed. Only SliderThumb has text that can show content, and has room for content in text. Not found in either: what it is for. |
| [TableBodyRowRenderer](../rhodist-pilot-spark-web/spark-ui-components-tablebodyrowrenderer.md) | @spark-ui/components | React | 52.3 | Both can respond to keys, take focus, be pressed and appear only sometimes. | Only TableBodyRowRenderer has a cell that can show content, has text that can show content, and has text in a cell. Not found in this one: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both can respond to keys, take focus, be pressed and appear only sometimes. | Only CollapsePanel has text that can show content. Not found in either: what it is for. |
| [DialogClose](../rhodist-pilot-bits-ui/bits-ui-dialogclose.md) | bits-ui | Svelte | 66.6 | Both can respond to keys, take focus, be pressed and appear only sometimes. | Only DialogClose has a button that can be disabled and show content, and has room for content in a button. Not found in this one: what it is for. |
| [ToolbarButton](../rhodist-pilot-bits-ui/bits-ui-toolbarbutton.md) | bits-ui | Svelte | 71.3 | Both can respond to keys, take focus, be pressed and appear only sometimes. | Only ToolbarButton has a button that can be disabled and show content, and has room for content in a button. Not found in this one: what it is for. |
| [PopoverClose](../rhodist-pilot-bits-ui/bits-ui-popoverclose.md) | bits-ui | Svelte | 65.6 | Both can respond to keys, be pressed and appear only sometimes. | Only this one can take focus. Only PopoverClose has a button that can show content, and has room for content in a button. Not found in this one: what it is for. |
| [RovingFocusGroupItem](../rhodist-pilot-primitives/radix-ui-react-roving-focus-rovingfocusgroupitem.md) | @radix-ui/react-roving-focus | React | 65.7 | Both can respond to keys, take focus, be pressed and appear only sometimes. | Only RovingFocusGroupItem has text that can react to focus and show content, and has room for content in text. Not found in either: what it is for. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
