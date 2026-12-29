---
name: Command
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/command/components/command.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 73.11
findings:
  - boolean input hygiene
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Command

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Command
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Command"]{1.0000, 1.0000, 0.6899, 0.4952, 0.0000, 0.7857, 0.9167, 1.0000, 0.0000, 0.8000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: id, ref, children, child. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input count.** The component takes 15 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **On/off inputs.** Some on/off inputs look like one choice split into several: disablePointerSelection / disableInitialScroll. Combine them into a single input that lists the options. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 79.7 KB of code from outside its repository, mostly from runed, svelte-toolbelt, inline-style-parser. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 47.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 3 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 2 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["CommandLabel"] --> c["Command"]
```

## Similarity

```mermaid
quadrantChart
    title Command
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Command: [0.93, 0.50] radius: 8, color: #1a7f37
    FocusScope: [0.27, 0.51]
    NzSlider: [0.26, 0.31]
    CollapsePanel: [0.25, 0.46]
    PopoverContent: [0.24, 0.57]
    Menu.SubmenuTrigger: [0.24, 0.62]
    DialogContent: [0.23, 0.58]
    SelectContent: [0.20, 0.52]
    AlertDialogContent: [0.18, 0.59]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FocusScope](../rhodist-pilot-primitives/radix-ui-react-focus-scope-focusscope.md) | @radix-ui/react-focus-scope | React | 73.7 | Both can respond to keys, take focus and show content. | Only this one can appear only sometimes, and has room for content in an application and text in an application. Not found in FocusScope: what it is for. |
| [NzSlider](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzslider.md) | ng-zorro-antd | Angular | 61.6 | Both can respond to keys, take focus and appear only sometimes, and have text that can show content. | Only this one has an application that can show content. Only NzSlider can react to hover. Not found in NzSlider: what it is for. |
| [CollapsePanel](../react-component-collapse/rc-component-collapse-collapsepanel.md) | @rc-component/collapse | React | 70.7 | Both can respond to keys, take focus and appear only sometimes, and have text that can show content. | Only CollapsePanel has text that can respond to keys, take focus and be pressed. Not found in CollapsePanel: what it is for. |
| [PopoverContent](../rhodist-pilot-primitives/radix-ui-react-popover-popovercontent.md) | @radix-ui/react-popover | React | 77.3 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | Only this one has room for content in an application, text in an application and room for content in text. Only PopoverContent has a dialog that can show content. Not found in PopoverContent: what it is for. |
| [Menu.SubmenuTrigger](../rhodist-pilot-spark-web/spark-ui-components-menu-submenutrigger.md) | @spark-ui/components | React | 80.0 | Both can respond to keys, take focus and appear only sometimes, and have text that can show content. | Only this one has room for content in an application, text in an application and room for content in text. Only Menu.SubmenuTrigger can control another part and react to focus, and has an icon that can show content. Not found in Menu.SubmenuTrigger: what it is for. |
| [DialogContent](../rhodist-pilot-primitives/radix-ui-react-dialog-dialogcontent.md) | @radix-ui/react-dialog | React | 77.9 | Both can respond to keys, take focus, appear only sometimes and show content. | Only this one has room for content in an application, text in an application and room for content in text. Only DialogContent has a dialog that can show content. Not found in DialogContent: what it is for. |
| [SelectContent](../rhodist-pilot-primitives/radix-ui-react-select-selectcontent.md) | @radix-ui/react-select | React | 74.5 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | This one is an application and SelectContent is a list box. Only this one has room for content in an application, text in an application and room for content in text. Only SelectContent can appear elsewhere on the page, and has a list box that can show content. |
| [AlertDialogContent](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialogcontent.md) | @radix-ui/react-alert-dialog | React | 78.4 | Both can respond to keys, take focus and appear only sometimes, and have room for content. | This one is an application and AlertDialogContent is an alert dialog. Only this one has room for content in an application, text in an application and room for content in text. Only AlertDialogContent has an alert dialog that can show content, and has a dialog that can show content. |
