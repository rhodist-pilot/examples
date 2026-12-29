---
name: SelectItem
repository: mui/base-ui
source: select/item/SelectItem.mjs
framework: React
written or installed: installed
author: MUI Team
score: 83.37
findings:
  - component description
  - controlled uncontrolled support
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
very similar components: none
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# SelectItem

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SelectItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["SelectItem"]{1.0000, 1.0000, 0.8036, 0.5000, 0.8572, 0.6667, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Code Quality

- **Complexity.** One function has 36 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `SelectItem.mjs:24`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `SelectItem.mjs:25`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `SelectItem.mjs:26`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 5.8 KB of code from outside its repository, mostly from @floating-ui/utils. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 34.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["SelectItemContext.Provider"] --> c["SelectItem"]
```

## Similarity

```mermaid
quadrantChart
    title SelectItem
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SelectItem · base-ui/react: [0.93, 0.50] radius: 8, color: #1a7f37
    SelectItem · radix-ui/react-select: [0.67, 0.32]
    ComboboxOption: [0.65, 0.40]
    ListboxOption: [0.65, 0.45]
    SelectItem · bits-ui: [0.61, 0.33]
    WaOption: [0.47, 0.34]
    CommandItem: [0.40, 0.26]
    CommandLinkItem: [0.40, 0.26]
    CarouselItem: [0.38, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [SelectItem · @radix-ui/react-select](../rhodist-pilot-primitives/radix-ui-react-select-selectitem.md) | @radix-ui/react-select | React | 72.8 | Both are options. Both have an option that can respond to keys, take focus, be pressed and react to hover. | Only SelectItem · @radix-ui/react-select has an option that can carry a label, react to focus and be disabled. |
| [ComboboxOption](../rhodist-pilot-headlessui/headlessui-vue-comboboxoption.md) | @headlessui/vue | Vue | 77.3 | Both are options. Both have an option that can take focus, be pressed, react to hover and be selected. | Only this one has an option that can respond to keys. Only ComboboxOption has an option that can react to focus and be disabled. |
| [ListboxOption](../rhodist-pilot-headlessui/headlessui-vue-listboxoption.md) | @headlessui/vue | Vue | 80.2 | Both are options. Both have an option that can take focus, be pressed, react to hover and be selected. | Only this one has an option that can respond to keys. Only ListboxOption has an option that can react to focus and be disabled. |
| [SelectItem · bits-ui](../rhodist-pilot-bits-ui/bits-ui-selectitem.md) | bits-ui | Svelte | 73.1 | Both are options. Both have an option that can be pressed, react to hover, be selected and show content. | Only this one has an option that can respond to keys and take focus. Only SelectItem · bits-ui can appear only sometimes, and has room for content in an option and room for content. |
| [WaOption](../rhodist-pilot-webawesome/awesome-me-webawesome-waoption.md) | @awesome.me/webawesome | Lit | 74.0 | Both are options. Both have an option that can react to hover, be selected and show content. | Only this one has an option that can respond to keys, take focus and be pressed. Only WaOption has an option that can be disabled, has text that can be hidden, and has room for content in an option. |
| [CommandItem](../rhodist-pilot-bits-ui/bits-ui-commanditem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be selected and show content. | Only this one has an option that can respond to keys and take focus. Only CommandItem can appear only sometimes, has an option that can be disabled, and has room for content in an option. Not found in CommandItem: what it is for. |
| [CommandLinkItem](../rhodist-pilot-bits-ui/bits-ui-commandlinkitem.md) | bits-ui | Svelte | 69.3 | Both have an option that can be pressed, react to hover, be selected and show content. | Only this one has an option that can respond to keys and take focus. Only CommandLinkItem can appear only sometimes, has an option that can be disabled, and has room for content in an option. Not found in CommandLinkItem: what it is for. |
| [CarouselItem](../rhodist-pilot-naive-ui/naive-ui-carouselitem.md) | naive-ui | Vue | 76.4 | Both are options. Both have an option that can take focus and show content. | Only this one has an option that can respond to keys, be pressed and react to hover. Only CarouselItem has an option that can be hidden, and has room for content in an option. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
