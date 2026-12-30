---
name: RefOptionList
repository: react-component/tree-select
source: es/OptionList.js
framework: React
written or installed: installed
author: smith3816@gmail.com
score: 72.71
findings:
  - component description
  - composed content
  - few runtime dependencies
  - focus management
  - form field name
  - form integration
  - simple functions
  - small files
  - style overrides
  - tree shakability
very similar components: none
component version: 1.19.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# RefOptionList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title RefOptionList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["RefOptionList"]{0.7143, 1.0000, 1.0000, 0.0000, 0.5952, 0.7472, 1.0000, 1.0000, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 442.1 KB of code from outside its repository, mostly from @rc-component/select, @rc-component/tree, @rc-component/trigger. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Code Quality

- **Complexity.** One function has 60 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 310 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `OptionList.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["Tree"] --> c["RefOptionList"]
  p1["UnstableContext.Provider"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RefOptionList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RefOptionList · rc-component/tree-select: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOptions: [0.38, 0.61]
    SelectContent: [0.36, 0.53]
    RefOptionList · rc-component/select: [0.34, 0.45]
    CommandList: [0.31, 0.33]
    FormField.CharactersCount: [0.30, 0.66]
    SelectList: [0.28, 0.66]
    ListboxOptions: [0.27, 0.66]
    Carousel: [0.22, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-vue-comboboxoptions.md) | @headlessui/vue | Vue | 79.3 | Both are list boxes. Both can appear only sometimes, and have a list box that can be pressed and show content. | Only this one can be hidden, and has text that can announce changes and show content. Only ComboboxOptions has a list box that can take several choices and carry a label, and has room for content in a list box. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can be hidden, has text that can announce changes, and has a list box that can be pressed. Only SelectContent can appear elsewhere on the page, respond to keys and take focus. |
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 69.6 | Both are list boxes. Both can appear only sometimes, and have a list box that can be pressed and show content. | Only this one can be hidden, and has text that can announce changes. Only RefOptionList · @rc-component/select can be selected and scroll, and has a group that can carry a label. |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one has text that can announce changes and show content, and has a list box that can be pressed. Only CommandList has a list box that can carry a label, and has room for content in a list box. |
| [FormField.CharactersCount](../rhodist-pilot-spark-web/spark-ui-components-formfield-characterscount.md) | @spark-ui/components | React | 82.1 | Both can be hidden and appear only sometimes, and have text that can announce changes and show content. | This one is a list box and FormField.CharactersCount is text. Only this one has a list box that can be pressed and show content, and has a tree. Only FormField.CharactersCount has text that can be hidden. |
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both are list boxes. Both have a list box that can show content. | Only this one has text that can announce changes and show content, and has a list box that can be pressed. Only SelectList has a list box that can be read-only, scroll and take several choices. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both have a list box that can show content. | Only this one has text that can announce changes and show content, and has a list box that can be pressed. Only ListboxOptions has a list box that can track an active item, run in a set direction and respond to keys. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both are list boxes. Both can be pressed, appear only sometimes and show content, and have a list box. | Only this one has text that can announce changes, and has a list box that can be pressed and show content. Only Carousel has a button that can be selected, react to hover and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
