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
rhodist version: source-28849daf2d67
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

- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: position, \_\_scopeSelect. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Form integration.** Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. _Effort: medium._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 20 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 54563 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 43. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 1590 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Deferred work.** Resolve or file issues for the TODO/FIXME/HACK comment. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Lint violations.** Fix these 5 errors. This does not affect the score. _Effort: medium._
  - `select.tsx:456`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:456`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1235`: Using a spread operator here creates a new object unnecessarily.
  - `select.tsx:1547`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `select.tsx:1547`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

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
    RefOptionList · rc-component/select: [0.27, 0.37]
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
| [RefOptionList · @rc-component/select](../react-component-select/rc-component-select-refoptionlist.md) | @rc-component/select | React | 66.7 | Both are list boxes. Both can appear only sometimes, and have a list box that can show content. | Only this one can appear elsewhere on the page, respond to keys and take focus. Only RefOptionList · @rc-component/select can be selected, has a list box that can be pressed, and has a group that can carry a label. |
| [AlertDialogContent](radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | This one is a list box and AlertDialogContent is an alert dialog. Only this one can appear elsewhere on the page. |
