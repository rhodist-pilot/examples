---
name: SelectItem
repository: rhodist-pilot/primitives
source: packages/react/select/src/select.tsx
framework: React
written or installed: written
owner: none
score: 71.48
findings:
  - component description
  - composed content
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
rhodist version: source-42e1f44fabbe
---

# SelectItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["SelectItem"]{1.0000, 1.0000, 0.7222, 0.0714, 0.8308, 0.5000, 0.5667, 1.0000, 0.3333, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, disabled, textValue, \_\_scopeSelect. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 20 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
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

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. _Effort: medium._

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
    ComboboxOption: [0.72, 0.60]
    ListboxOption: [0.72, 0.65]
    SelectItem · base-ui/react: [0.67, 0.70]
    SelectItem · bits-ui: [0.47, 0.53]
    WaOption: [0.47, 0.54]
    CommandItem: [0.38, 0.46]
    CommandLinkItem: [0.38, 0.46]
    Select.Item: [0.34, 0.64]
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
