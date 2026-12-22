---
name: TabsList
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/tabs/components/tabs-list.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 64.49
findings:
  - component description
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - TabList
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# TabsList

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TabsList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["TabsList"]{1.0000, 1.0000, 0.3750, 0.0714, 0.0000, 0.7857, 0.9167, 1.0000, 0.2500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: child, children, id, ref. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: child, children, id, ref. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.1 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title TabsList
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TabsList · bits-ui: [0.93, 0.50] radius: 8, color: #1a7f37
    TabList · headlessui/vue: [0.77, 0.82]
    TabsList · radix-ui/react-tabs: [0.55, 0.75]
    TabList · fixture/feature-vue-compound: [0.41, 0.97]
    TabNavList: [0.39, 0.57]
    TabList · acme/react: [0.38, 0.46]
    Separator · bits-ui: [0.32, 0.52]
    Separator · radix-ui/react-separator: [0.29, 0.89]
    ToolbarSeparator: [0.29, 0.63]
```

The most similar is TabList · @headlessui/vue. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TabList · @headlessui/vue](../rhodist-pilot-headlessui/headlessui-vue-tablist.md) | @headlessui/vue | Vue | 83.6 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list and room for content. |
| [TabsList · @radix-ui/react-tabs](../rhodist-pilot-primitives/radix-ui-react-tabs-tabslist.md) | @radix-ui/react-tabs | React | 79.6 | Both are tab lists. Both have a tab list that can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list. Only TabsList · @radix-ui/react-tabs can react to focus, take focus and be pressed. |
| [TabList · @fixture/feature-vue-compound](../rhodist-pilot-known-components/fixture-feature-vue-compound-tablist.md) | @fixture/feature-vue-compound | Vue | 93.8 | Both are tab lists. Both have a tab list that can show content, and have room for content in a tab list. | Only this one can appear only sometimes, has a tab list that can run in a set direction, and has room for content. Only TabList · @fixture/feature-vue-compound has a tab list that can carry a label. |
| [TabNavList](../react-component-tabs/rc-component-tabs-tabnavlist.md) | @rc-component/tabs | React | 68.5 | Both are tab lists. Both can appear only sometimes and show content, and have a tab list that can run in a set direction. | Only this one has a tab list that can show content, and has room for content. Only TabNavList has a tab list that can respond to keys, and has a button that can carry a label and show content. |
| [TabList · @acme/react](../rhodist-pilot-acme-design-system/acme-react-tablist.md) | @acme/react | React | 62.1 | Both are tab lists. Both have a tab list that can show content, and have room for content in a tab list. | Only this one can appear only sometimes, has a tab list that can run in a set direction, and has room for content. Only TabList · @acme/react has a tab list that can respond to keys and carry a label. |
| [Separator · bits-ui](bits-ui-separator.md) | bits-ui | Svelte | 65.5 | Both can run in a set direction, appear only sometimes and show content, and have room for content. | Only Separator · bits-ui can be hidden. Not found in Separator · bits-ui: what it is for. |
| [Separator · @radix-ui/react-separator](../rhodist-pilot-primitives/radix-ui-react-separator-separator.md) | @radix-ui/react-separator | React | 87.8 | Both can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list. Not found in Separator · @radix-ui/react-separator: what it is for. |
| [ToolbarSeparator](../rhodist-pilot-primitives/radix-ui-react-toolbar-toolbarseparator.md) | @radix-ui/react-toolbar | React | 72.4 | Both can run in a set direction and show content. | Only this one can appear only sometimes, and has room for content in a tab list. Not found in ToolbarSeparator: what it is for. |
