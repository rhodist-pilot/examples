---
name: SelectList
repository: mui/base-ui
source: select/list/SelectList.mjs
framework: React
written or installed: installed
author: MUI Team
score: 82.19
findings:
  - component description
  - few runtime dependencies
  - focus management
  - form integration
  - input defaults
  - null tolerance
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectList"]{0.9048, 1.0000, 0.8000, 0.5714, 0.8572, 1.0000, 1.0000, 0.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Code Quality

- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectList.mjs:18`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectList.mjs:19`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectList.mjs:20`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

## Similarity

```mermaid
quadrantChart
    title SelectList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectList: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOptions: [0.42, 0.45]
    ListboxOptions: [0.40, 0.50]
    SelectPopup: [0.32, 0.36]
    SelectContent: [0.32, 0.37]
    CommandList: [0.30, 0.18]
    RefOptionList · rc-component/select: [0.28, 0.24]
    RefOptionList · rc-component/tree-select: [0.28, 0.34]
    Carousel: [0.18, 0.12]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-vue-comboboxoptions.md) | @headlessui/vue | Vue | 79.3 | Both are list boxes. Both have a list box that can take several choices and show content. | Only this one has a list box that can be read-only and scroll. Only ComboboxOptions has a list box that can be pressed and carry a label, and has room for content in a list box. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both have a list box that can take several choices and show content. | Only this one has a list box that can be read-only and scroll. Only ListboxOptions has a list box that can track an active item, run in a set direction and respond to keys. |
| [SelectPopup](base-ui-react-selectpopup.md) | @base-ui/react | React | 73.5 | Both can take several choices, scroll, be read-only and show content. | Only SelectPopup can respond to keys. Not found in SelectPopup: what it is for. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both have a list box that can show content. | Only this one has a list box that can be read-only, scroll and take several choices. Only SelectContent can appear elsewhere on the page, respond to keys and take focus. |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both are list boxes. Both have a list box that can show content. | Only this one has a list box that can be read-only, scroll and take several choices. Only CommandList can appear only sometimes, has a list box that can carry a label, and has room for content in a list box. |
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both are list boxes. Both can scroll, and have a list box that can show content. | Only this one has a list box that can be read-only and take several choices. Only RefOptionList · @rc-component/select can be selected, has a list box that can be pressed, and has a group that can carry a label. |
| [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) | @rc-component/tree-select | React | 72.7 | Both are list boxes. Both have a list box that can show content. | Only this one has a list box that can be read-only, scroll and take several choices. Only RefOptionList · @rc-component/tree-select has text that can announce changes and show content, and has a list box that can be pressed. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both are list boxes. Both can show content, and have a list box. | Only this one has a list box that can be read-only, scroll and take several choices. Only Carousel has a button that can be selected, react to hover and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
