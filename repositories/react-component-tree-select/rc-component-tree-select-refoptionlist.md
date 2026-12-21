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
rhodist version: source-42e1f44fabbe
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 442.1 KB of code from outside its repository, most of it from @rc-component/select, @rc-component/tree, @rc-component/trigger. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 60. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 310 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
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
    RefOptionList · rc-component/select: [0.34, 0.40]
    CommandList: [0.31, 0.33]
    FormField.CharactersCount: [0.30, 0.63]
    SelectList: [0.28, 0.64]
    ListboxOptions: [0.27, 0.66]
    Carousel: [0.22, 0.27]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-vue-comboboxoptions.md) | @headlessui/vue | Vue | 79.3 | Both are list boxes. Both can appear only sometimes, and have a list box that can be pressed and show content. | Only this one can be hidden, and has text that can announce changes and show content. Only ComboboxOptions has a list box that can take several choices and carry a label, and has room for content in a list box. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can be hidden, has text that can announce changes, and has a list box that can be pressed. Only SelectContent can appear elsewhere on the page, respond to keys and take focus. |
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can be pressed and show content. | Only this one can be hidden, and has text that can announce changes. Only RefOptionList · @rc-component/select can be selected and scroll, and has a group that can carry a label. |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one has text that can announce changes and show content, and has a list box that can be pressed. Only CommandList has a list box that can carry a label, and has room for content in a list box. |
| [FormField.CharactersCount](../rhodist-pilot-spark-web/spark-ui-components-formfield-characterscount.md) | @spark-ui/components | React | 80.7 | Both can be hidden and appear only sometimes, and have text that can announce changes and show content. | This one is a list box and FormField.CharactersCount is text. Only this one has a list box that can be pressed and show content, and has a tree. Only FormField.CharactersCount has text that can be hidden. |
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 81.0 | Both are list boxes. Both have a list box that can show content. | Only this one has text that can announce changes and show content, and has a list box that can be pressed. Only SelectList has a list box that can be read-only, scroll and take several choices. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both have a list box that can show content. | Only this one has text that can announce changes and show content, and has a list box that can be pressed. Only ListboxOptions has a list box that can track an active item, run in a set direction and respond to keys. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both are list boxes. Both can be pressed, appear only sometimes and show content, and have a list box. | Only this one has text that can announce changes, and has a list box that can be pressed and show content. Only Carousel has a button that can be selected, react to hover and respond to keys. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
