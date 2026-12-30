---
name: SelectContent
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 74.52
findings:
  - component description
  - composed content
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

# SelectContent

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["SelectContent"]{1.0000, 1.0000, 0.8333, 0.2619, 0.8308, 0.5000, 0.5667, 1.0000, 1.0000, 0.1667, 0.3000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: position, \_\_scopeSelect. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Use in forms.** The component doesn't work in a form the way built-in controls do. Support a name, a value and a change event. _Effort: medium._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 20 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 133.1 KB of code from outside its repository, mostly from @floating-ui/core, @floating-ui/dom, tslib. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 54.6 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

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
  p0["DismissableLayer"] --> c["SelectContent"]
  p1["FocusScope"] --> c
  p2["Presence"] --> c
  p3["RemoveScroll"] --> c
  p4["SelectContentFragment"] --> c
  p5["SelectContentImpl"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SelectContent
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectContent: [0.93, 0.50] radius: 8, color: #1a7f37
    CommandList: [0.38, 0.30]
    ListboxOptions: [0.37, 0.63]
    RefOptionList · rc-component/tree-select: [0.36, 0.47]
    SelectList: [0.32, 0.63]
    ComboboxOptions: [0.31, 0.58]
    Carousel: [0.27, 0.24]
    RefOptionList · rc-component/select: [0.27, 0.42]
    AlertDialogContent: [0.24, 0.57]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [CommandList](../rhodist-pilot-bits-ui/bits-ui-commandlist.md) | bits-ui | Svelte | 62.7 | Both are list boxes. Both can appear only sometimes, have a list box that can show content, and have room for content. | Only this one can appear elsewhere on the page, respond to keys and take focus. Only CommandList has a list box that can carry a label, and has room for content in a list box. |
| [ListboxOptions](../rhodist-pilot-headlessui/headlessui-vue-listboxoptions.md) | @headlessui/vue | Vue | 82.1 | Both are list boxes. Both can respond to keys and take focus, and have a list box that can show content. | Only this one can appear elsewhere on the page and appear only sometimes, and has room for content. Only ListboxOptions has a list box that can track an active item, run in a set direction and take several choices. |
| [RefOptionList · @rc-component/tree-select](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) | @rc-component/tree-select | React | 72.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can appear elsewhere on the page, respond to keys and take focus. Only RefOptionList · @rc-component/tree-select can be hidden, has text that can announce changes, and has a list box that can be pressed. |
| [SelectList](../mui-base-ui/base-ui-react-selectlist.md) | @base-ui/react | React | 82.2 | Both are list boxes. Both have a list box that can show content. | Only this one can appear elsewhere on the page, respond to keys and take focus. Only SelectList has a list box that can be read-only, scroll and take several choices. |
| [ComboboxOptions](../rhodist-pilot-headlessui/headlessui-vue-comboboxoptions.md) | @headlessui/vue | Vue | 79.3 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can appear elsewhere on the page, respond to keys and take focus. Only ComboboxOptions has a list box that can be pressed, take several choices and carry a label. |
| [Carousel](../rhodist-pilot-naive-ui/naive-ui-carousel.md) | naive-ui | Vue | 59.2 | Both are list boxes. Both can respond to keys, take focus and appear only sometimes, and have a list box. | Only this one can appear elsewhere on the page, and has a list box that can show content. Only Carousel has a button that can be selected, react to hover and be pressed. |
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 69.6 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can appear elsewhere on the page, respond to keys and take focus. Only RefOptionList · @rc-component/select can be selected, has a list box that can be pressed, and has a group that can carry a label. |
| [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | This one is a list box and AlertDialogContent is an alert dialog. Only this one can appear elsewhere on the page. |
