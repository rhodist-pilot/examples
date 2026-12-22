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
rhodist version: source-28849daf2d67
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

- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: id, ref, children, child. _Effort: small._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input count.** The component takes 15 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Boolean inputs.** Replace mutually exclusive boolean inputs with a single enum: disablePointerSelection / disableInitialScroll. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 79.7 KB of code from outside its repository, most of it from runed, svelte-toolbelt, inline-style-parser. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The raw bundle is 47523 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 3 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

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
