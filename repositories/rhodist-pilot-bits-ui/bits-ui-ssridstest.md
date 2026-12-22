---
name: SsrIdsTest
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/internal/ssr-ids.test.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 66.19
findings:
  - accessibility tests
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - state coverage
  - style overrides
  - translatable text
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-28849daf2d67
---

# SsrIdsTest

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title SsrIdsTest
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["SsrIdsTest"]{1.0000, 0.5000, 0.1000, 0.5200, 0.7857, 1.0000, 1.0000, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 5 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Testing

- **Accessibility tests.** Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 722889 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 83742 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 191.3 KB of code from outside its repository, most of it from runed, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Calendar.Root"] --> c["SsrIdsTest"]
  p1["Combobox.Input"] --> c
  p2["Combobox.Root"] --> c
  p3["Combobox.Trigger"] --> c
  p4["ContextMenu.Root"] --> c
  p5["ContextMenu.Trigger"] --> c
  p6["DateRangePicker.Root"] --> c
  p7["NavigationMenu.Item"] --> c
  p8["NavigationMenu.Link"] --> c
  p9["NavigationMenu.List"] --> c
  p10["4 more"] --> c
```

## Similarity

```mermaid
quadrantChart
    title SsrIdsTest
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    SsrIdsTest: [0.93, 0.50] radius: 8, color: #1a7f37
    Sender: [0.32, 0.64]
    PurePanel: [0.29, 0.54]
    NavigationMenuLink: [0.28, 0.60]
    NavigationMenuTrigger: [0.28, 0.59]
    FloatButtonGroup: [0.27, 0.61]
    Breadcrumb: [0.26, 0.73]
    WaBreadcrumb: [0.25, 0.61]
    WaStepper: [0.25, 0.66]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Sender](../ant-design-x/ant-design-x-sender.md) | @ant-design/x | React | 74.5 | Both have a link that can take focus, be pressed, show content and go somewhere. | Only this one has a link that can react to focus, respond to keys and react to hover. Only Sender has a text field that can react to pasting and react to focus, and has a link that can be disabled. Not found in Sender: what it is for. |
| [PurePanel](../rhodist-pilot-ant-design/antd-components-float-button-purepanel-purepanel.md) | antd | React | 68.4 | Both have a link that can take focus, be pressed, show content and go somewhere. | Only this one has a link that can react to focus, respond to keys and mark the current item. Only PurePanel has a link that can be disabled, has text that can carry a label, and has text in a link. Not found in PurePanel: what it is for. |
| [NavigationMenuLink](bits-ui-navigationmenulink.md) | bits-ui | Svelte | 72.0 | Both have a link that can react to focus, respond to keys, react to hover and mark the current item. | This one is a navigation and NavigationMenuLink is a link. Only this one has a navigation that can carry a label, has a button that can react to hover, and has text that can control another part. |
| [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md) | bits-ui | Svelte | 71.3 | Both have a button that can react to hover, control another part and open and close, and have text that can control another part. | This one is a navigation and NavigationMenuTrigger is a button. Only this one has a link that can react to focus, respond to keys and react to hover. |
| [FloatButtonGroup](../rhodist-pilot-ant-design/antd-floatbuttongroup.md) | antd | React | 73.0 | Both have a link that can take focus, be pressed, show content and go somewhere. | Only this one has a link that can react to focus, respond to keys and mark the current item. Only FloatButtonGroup has a link that can be disabled, has text that can carry a label, and has text in a link. Not found in FloatButtonGroup: what it is for. |
| [Breadcrumb](../rhodist-pilot-ant-design/antd-breadcrumb.md) | antd | React | 79.8 | Both are navigations. Both have a list that can show content, have a list item that can show content, have text that can show content, and have room for content in a list. | Only this one has a link that can react to focus, respond to keys and react to hover. Only Breadcrumb has a list in a navigation, text in a list item and a list item in a list. |
| [WaBreadcrumb](../rhodist-pilot-webawesome/awesome-me-webawesome-wabreadcrumb.md) | @awesome.me/webawesome | Lit | 73.0 | Both are navigations. Both have a navigation that can carry a label and show content, have text that can show content, and have room for content in a navigation. | Only this one has a link that can react to focus, respond to keys and react to hover. Only WaBreadcrumb has text that can be hidden. |
| [WaStepper](../rhodist-pilot-webawesome/awesome-me-webawesome-wastepper.md) | @awesome.me/webawesome | Lit | 75.9 | Both are navigations. Both can be pressed, have a navigation that can carry a label, have a list that can show content, and have text that can show content. | Only this one has a link that can react to focus, respond to keys and react to hover. Only WaStepper has a navigation that can be pressed, and has a group that can be pressed and carry a label. |
