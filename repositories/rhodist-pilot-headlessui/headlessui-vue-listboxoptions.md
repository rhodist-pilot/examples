---
name: ListboxOptions
repository: rhodist-pilot/headlessui
source: packages/@headlessui-vue/src/components/listbox/listbox.ts
framework: Vue
written or installed: written
owner: none
score: 82.06
findings:
  - component description
  - edge case coverage
  - focus management
  - form integration
  - input documentation
  - simple functions
  - small files
  - state coverage
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 1.7.22
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# ListboxOptions

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ListboxOptions
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ListboxOptions"]{0.9048, 1.0000, 1.0000, 0.0714, 0.8308, 1.0000, 0.6322, 1.0000, 1.0000, 0.8000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: as, static, unmount, id. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Code Quality

- **Complexity.** One function has 36 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 724 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

#### Composition & Integration

- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 46.3 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  c["ListboxOptions"] --> u0["Form"]
  c --> u1["Listbox"]
  c --> u2["MultipleElements"]
  c --> u3["MultiSelect"]
```

**Components built on ListboxOptions**

- [Form](playground-vue-form.md)
- [Listbox](playground-vue-listbox.md)
- [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md)
- [MultiSelect](playground-vue-playgrounds-vue-src-components-listbox-multi-select-multiselect.md)

## Similarity

```mermaid
quadrantChart
    title ListboxOptions
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ListboxOptions: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOptions: [0.44, 0.45]
    SelectList: [0.40, 0.50]
    SelectContent: [0.37, 0.37]
    CommandList: [0.35, 0.18]
    Listbox: [0.29, 0.03]
    MultipleElements: [0.27, 0.06]
    RefOptionList · rc-component/tree-select: [0.27, 0.34]
    RefOptionList · rc-component/select: [0.25, 0.29]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOptions](headlessui-vue-comboboxoptions.md) | @headlessui/vue | Vue | 79.3 | Both are list boxes. Both have a list box that can take several choices, carry a label and show content. | Only this one has a list box that can track an active item, run in a set direction and respond to keys. Only ComboboxOptions can appear only sometimes, has a list box that can be pressed, and has room for content in a list box. |
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both are list boxes. Both have a list box that can take several choices and show content. | Only this one has a list box that can track an active item, run in a set direction and respond to keys. Only SelectList has a list box that can be read-only and scroll. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can respond to keys and take focus, and have a list box that can show content. | Only this one has a list box that can track an active item, run in a set direction and take several choices. Only SelectContent can appear elsewhere on the page and appear only sometimes, and has room for content. |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both are list boxes. Both have a list box that can carry a label and show content. | Only this one has a list box that can track an active item, run in a set direction and respond to keys. Only CommandList can appear only sometimes, and has room for content in a list box and room for content. |
| [Listbox](playground-vue-listbox.md) | playground-vue | Vue | 54.1 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | Only Listbox has an option that can react to focus, take focus and be pressed. Not found in Listbox: what it is for. |
| [MultipleElements](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) | playground-vue | Vue | 55.7 | Both have a list box that can track an active item, run in a set direction, respond to keys and take focus. | This one is a list box and MultipleElements is a text field. Only MultipleElements has an option that can react to focus, take focus and be pressed. |
| [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) | @rc-component/tree-select | React | 72.7 | Both are list boxes. Both have a list box that can show content. | Only this one has a list box that can track an active item, run in a set direction and respond to keys. Only RefOptionList · @rc-component/tree-select has text that can announce changes and show content, and has a list box that can be pressed. |
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 69.6 | Both are list boxes. Both can carry a label, and have a list box that can show content. | Only this one has a list box that can track an active item, run in a set direction and respond to keys. Only RefOptionList · @rc-component/select can be selected, has a list box that can be pressed, and has a group that can carry a label. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
