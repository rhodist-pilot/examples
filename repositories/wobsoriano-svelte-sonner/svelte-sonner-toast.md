---
name: Toast
repository: wobsoriano/svelte-sonner
source: dist/Toast.svelte
framework: Svelte
written or installed: installed
author: sorianorobertc@gmail.com
score: 69.66
findings:
  - component description
  - controlled uncontrolled support
  - element access
  - empty state handling
  - error containment
  - few inputs
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - translatable text
very similar components: none
component version: 1.2.3
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Toast

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Toast
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Toast"]{1.0000, 1.0000, 0.5659, 0.1270, 1.0000, 0.6250, 1.0000, 0.0000, 0.2308, 0.6250, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._
- **Translatable text.** The component has 0 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: toast, index, expanded, invert, position, visibleToasts, expandByDefault, closeButton, interacting, cancelButtonStyle, actionButtonStyle, duration, descriptionClass, classes, unstyled, defaultRichColors, gap, swipeDirections, closeButtonAriaLabel, pauseWhenPageIsHidden, class. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Optional inputs left out.** The component uses 7 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **Input count.** The component takes 27 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Code Quality

- **Complexity.** One function has 27 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 585 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Toast.svelte:177`: Expected expression to be used
  - `Toast.svelte:178`: Expected expression to be used

#### Composition & Integration

- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Performance

- **Bundle size.** The component's code is 42.2 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Loader"] --> c["Toast"]
  c --> u0["Toaster"]
```

**Components built on Toast**

- [Toaster](svelte-sonner-toaster.md)

## Similarity

```mermaid
quadrantChart
    title Toast
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Toast · svelte-sonner: [0.93, 0.50] radius: 8, color: #1a7f37
    DateRangePopup: [0.46, 0.58]
    Toast · radix-ui/react-toast: [0.37, 0.53]
    Toaster: [0.37, 0.46]
    ProgressTracker.Step: [0.36, 0.73]
    NzPaginationItem: [0.34, 0.64]
    ListItem: [0.33, 0.70]
    MenuItem: [0.31, 0.64]
    FileUpload.RejectedFile: [0.31, 0.67]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [DateRangePopup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both are list items. Both have a list item that can react to hover and be pressed, and have a button that can carry a label and show content. | Only this one has a list item that can announce changes and take drag and drop. Only DateRangePopup has a list that can show content, has a button that can be disabled, and has text that can show content. |
| [Toast · @radix-ui/react-toast](../rhodist-pilot-primitives/radix-ui-react-toast-toast.md) | @radix-ui/react-toast | React | 71.5 | Both are list items. Both have a list item that can take focus, react to hover and be pressed. | Only this one has a list item that can announce changes and take drag and drop, and has a button that can carry a label. Only Toast · @radix-ui/react-toast has a list item that can respond to keys and show content, and has a status that can show content. |
| [Toaster](svelte-sonner-toaster.md) | svelte-sonner | Svelte | 67.4 | Both have a list item that can announce changes, take drag and drop, take focus and react to hover. | This one is a list item and Toaster is a region. Only Toaster has a list that can take drag and drop, be pressed and react to hover. |
| [ProgressTracker.Step](../rhodist-pilot-spark-web/spark-ui-components-progresstracker-step.md) | @spark-ui/components | React | 83.7 | Both are list items. Both have a button that can carry a label and be pressed, and have a button in a list item and a list item. | Only this one has a list item that can announce changes, take drag and drop and take focus. Only ProgressTracker.Step has a list item that can mark the current item, and has a button that can be disabled. |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both have a list item that can be pressed, have a button that can carry a label, and have a button in a list item. | Only this one has a list item that can announce changes, take drag and drop and take focus. Only NzPaginationItem has a list item that can carry a label and show content, and has a button that can be disabled. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both are list items. Both can react to hover, have a button that can carry a label and be pressed, and have a button in a list item. | Only this one has a list item that can announce changes, take drag and drop and take focus. Only ListItem has a list item that can carry a label, and has text that can react to hover and be pressed. |
| [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) | @rc-component/menu | React | 78.0 | Both are list items. Both can appear only sometimes, and have a list item that can take focus and be pressed. | Only this one has a list item that can announce changes, take drag and drop and react to hover. Only MenuItem has a list item that can react to focus, respond to keys and be disabled. |
| [FileUpload.RejectedFile](../rhodist-pilot-spark-web/spark-ui-components-fileupload-rejectedfile.md) | @spark-ui/components | React | 80.0 | Both are list items. Both can announce changes, have a button that can show content and be pressed, and have a button in a list item. | Only this one has a list item that can announce changes, take drag and drop and take focus. Only FileUpload.RejectedFile has a button that can announce changes, show that it is busy and be disabled. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
