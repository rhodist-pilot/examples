---
name: RefOptionList
repository: react-component/select
source: es/OptionList.js
framework: React
written or installed: installed
owner: none
score: 66.72
findings:
  - component description
  - composed content
  - few runtime dependencies
  - focus management
  - form field name
  - form integration
  - keyboard operability
  - semantic elements
  - simple functions
  - small files
  - style overrides
  - translatable text
  - tree shakability
very similar components: none
component version: 1.12.1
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
  curve c["RefOptionList"]{0.5833, 1.0000, 1.0000, 0.0000, 0.5238, 0.7245, 1.0000, 0.4286, 0.3000, 1.0000}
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

#### Internationalization

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Performance

- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 112.6 KB of code from outside its repository, most of it from @rc-component/virtual-list, @rc-component/util, react-is. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Focus management.** Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. _Effort: medium._
- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._
- **Form field names.** Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. _Effort: small._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 82. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 392 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 11 errors. This does not affect the score. _Effort: medium._

  <details>
  <summary>All 11</summary>

  - `OptionList.js:1`: '\_extends' is a function.
  - `OptionList.js:56`: React Hook useMemo has a missing dependency: 'flattenOptions'
  - `OptionList.js:56`: React Hook useMemo has unnecessary dependency: lockOptions
  - `OptionList.js:56`: React Hook useMemo has unnecessary dependency: open
  - `OptionList.js:75`: React Hook useCallback has a missing dependency: 'rawValues'
  - `OptionList.js:76`: React Hook useCallback has a complex expression in the dependency array.
  - `OptionList.js:111`: React Hook useEffect has missing dependencies: 'setActive', 'getEnabledActiveIndex', and 'defaultActiveFirstOption'
  - `OptionList.js:119`: React Hook useCallback has a missing dependency: 'rawValues'
  - `OptionList.js:120`: React Hook useCallback has a complex expression in the dependency array.
  - `OptionList.js:133`: React Hook useEffect has missing dependencies: 'memoFlattenOptions', 'setActive', 'rawValues', 'rawValues.size', and 'multiple'
  - `OptionList.js:382`: Variable 'children' is declared but never used. Unused variables should start with a '\_'.

  </details>
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["List"] --> c["RefOptionList"]
  p1["TransBtn"] --> c
```

## Similarity

```mermaid
quadrantChart
    title RefOptionList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    RefOptionList · rc-component/select: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOptions: [0.37, 0.71]
    RefOptionList · rc-component/tree-select: [0.34, 0.60]
    CommandList: [0.31, 0.43]
    SelectList: [0.28, 0.74]
    Carousel: [0.28, 0.37]
    SelectContent: [0.27, 0.63]
    ListboxOptions: [0.25, 0.76]
    ListBody: [0.22, 0.65]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-vue-comboboxoptions.md) | @headlessui/vue | Vue | 79.3 | Both are list boxes. Both can carry a label, and have a list box that can be pressed and show content. | Only this one can be selected and scroll, and has a group that can carry a label. Only ComboboxOptions has a list box that can take several choices. |
| [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) | @rc-component/tree-select | React | 72.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can be pressed and show content. | Only this one can be selected and scroll, and has a group that can carry a label. Only RefOptionList · @rc-component/tree-select can be hidden, and has text that can announce changes. |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both are list boxes. Both can carry a label and appear only sometimes, and have a list box that can show content. | Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. |
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 81.0 | Both are list boxes. Both can scroll, and have a list box that can show content. | Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. Only SelectList has a list box that can be read-only and take several choices. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both are list boxes. Both can be selected, react to hover and be pressed, and have a list box. | Only this one has a list box that can be pressed and show content, and has a group that can carry a label. Only Carousel has a button that can respond to keys and take focus, and has an icon that can draw a picture. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. Only SelectContent can appear elsewhere on the page, respond to keys and take focus. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both can carry a label, and have a list box that can show content. | Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. Only ListboxOptions has a list box that can track an active item, run in a set direction and respond to keys. |
| [ListBody](../rhodist-pilot-ant-design/antd-listbody.md) | antd | React | 75.5 | Both can scroll, react to hover, be disabled and carry a label. | This one is a list box and ListBody is a list. Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
