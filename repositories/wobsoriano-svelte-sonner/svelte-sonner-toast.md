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
rhodist version: source-42e1f44fabbe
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

- **Pluralization.** Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. _Effort: medium._
- **Translatable text.** Wrap the 0 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: toast, index, expanded, invert, position, visibleToasts, expandByDefault, closeButton, interacting, cancelButtonStyle, actionButtonStyle, duration, descriptionClass, classes, unstyled, defaultRichColors, gap, swipeDirections, closeButtonAriaLabel, pauseWhenPageIsHidden, class. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. _Effort: medium._
- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 7 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input count.** The component takes 27 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 27. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 585 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `Toast.svelte:177`: Expected expression to be used
  - `Toast.svelte:178`: Expected expression to be used

#### Composition & Integration

- **SSR compatibility.** Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. _Effort: medium._

#### Performance

- **Bundle size.** The raw bundle is 42185 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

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

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
