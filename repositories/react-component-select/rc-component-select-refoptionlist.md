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
rhodist version: source-104857db1256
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

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 112.6 KB of code from outside its repository, mostly from @rc-component/virtual-list, @rc-component/util, react-is. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Accessibility

- **Keyboard focus.** People using a keyboard can lose their place when this component opens or closes. Move focus inside when it opens, keep it there while it's open, and return it when it closes. _Effort: medium._
- **Keyboard use.** Some controls can't be used with a keyboard. Make every control work from the keyboard: Enter and Space to activate, arrow keys in menus, Escape to close. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._
- **Form field names.** Some form fields have no name for screen readers to announce. Give every form field a label. Placeholder text doesn't count. _Effort: small._

#### Code Quality

- **Complexity.** One function has 82 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 392 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 11 errors. Fix each one. This does not affect the score. _Effort: medium._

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
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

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
    SelectList: [0.28, 0.76]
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
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both are list boxes. Both can scroll, and have a list box that can show content. | Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. Only SelectList has a list box that can be read-only and take several choices. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both are list boxes. Both can be selected, react to hover and be pressed, and have a list box. | Only this one has a list box that can be pressed and show content, and has a group that can carry a label. Only Carousel has a button that can respond to keys and take focus, and has an icon that can draw a picture. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. Only SelectContent can appear elsewhere on the page, respond to keys and take focus. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both can carry a label, and have a list box that can show content. | Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. Only ListboxOptions has a list box that can track an active item, run in a set direction and respond to keys. |
| [ListBody](../rhodist-pilot-ant-design/antd-listbody.md) | antd | React | 75.5 | Both can scroll, react to hover, be disabled and carry a label. | This one is a list box and ListBody is a list. Only this one can be selected, has a list box that can be pressed, and has a group that can carry a label. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
