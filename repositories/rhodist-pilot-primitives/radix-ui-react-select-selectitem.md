---
name: SelectItem
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 72.83
findings:
  - component description
  - controlled uncontrolled support
  - edge case coverage
  - few runtime dependencies
  - few todos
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

# SelectItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectItem"]{1.0000, 1.0000, 0.7222, 0.0714, 0.8308, 0.5000, 0.5667, 1.0000, 0.3333, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: value, disabled, textValue, \_\_scopeSelect. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 2 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 20 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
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

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Primitive.div"] --> c["SelectItem"]
```

## Similarity

```mermaid
quadrantChart
    title SelectItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectItem · radix-ui/react-select: [0.93, 0.50] radius: 8, color: #1a7f37
    ComboboxOption: [0.72, 0.57]
    ListboxOption: [0.72, 0.62]
    SelectItem · base-ui/react: [0.67, 0.68]
    SelectItem · bits-ui: [0.47, 0.50]
    WaOption: [0.47, 0.52]
    CommandItem: [0.38, 0.44]
    CommandLinkItem: [0.38, 0.44]
    Select.Item: [0.34, 0.62]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both are options. Both have an option that can react to focus, take focus, be pressed and react to hover. | Only this one can appear elsewhere on the page, and has an option that can carry a label and respond to keys. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both are options. Both have an option that can react to focus, take focus, be pressed and react to hover. | Only this one can appear elsewhere on the page, and has an option that can carry a label and respond to keys. |
| [SelectItem · @base-ui/react](../mui-base-ui/base-ui-react-selectitem.md) | @base-ui/react | React | 83.4 | Both are options. Both have an option that can respond to keys, take focus, be pressed and react to hover. | Only this one has an option that can carry a label, react to focus and be disabled. |
| [SelectItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectitem.md) | bits-ui | Svelte | 73.1 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one has an option that can carry a label, respond to keys and react to focus. Only SelectItem · bits-ui can appear only sometimes, and has room for content in an option and room for content. |
| [WaOption](../rhodist-pilot-webawesome/awesome-me-webawesome-waoption.md) | @awesome.me/webawesome | Lit | 74.0 | Both are options. Both have an option that can react to hover, be disabled, be selected and show content. | Only this one has an option that can carry a label, respond to keys and react to focus. Only WaOption can appear only sometimes, has text that can be hidden, and has room for content in an option. |
| [CommandItem](../rhodist-pilot-bits-ui/bits-ui-commanditem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Only this one has an option that can carry a label, respond to keys and react to focus. Only CommandItem can appear only sometimes, and has room for content in an option and room for content. Not found in CommandItem: what it is for. |
| [CommandLinkItem](../rhodist-pilot-bits-ui/bits-ui-commandlinkitem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be disabled and be selected. | Only this one has an option that can carry a label, respond to keys and react to focus. Only CommandLinkItem can appear only sometimes, and has room for content in an option and room for content. Not found in CommandLinkItem: what it is for. |
| [Select.Item](../rhodist-pilot-spark-web/spark-ui-components-select-item.md) | @spark-ui/components | React | 80.0 | Both are options. Both have an option that can be disabled and show content. | Only this one has an option that can carry a label, respond to keys and react to focus. Only Select.Item has an option that can hold a value, and has room for content in an option. |
