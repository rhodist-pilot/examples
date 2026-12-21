---
name: Transition
repository: rhodist-pilot/headlessui
source: packages/@headlessui-react/src/components/transition/transition.tsx
framework: React
written or installed: written
owner: none
score: 68.46
findings:
  - component description
  - deprecation hygiene
  - edge case coverage
  - error containment
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - input naming
  - loading state handling
  - null tolerance
  - simple functions
  - small files
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
very similar components: none
component version: 2.2.10
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Transition

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Transition
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Transition"]{1.0000, 0.6429, 0.0714, 0.8462, 0.8572, 0.7003, 1.0000, 1.0000, 0.1765, 0.6250, 0.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Versioning & Stability

- **Deprecations.** Annotate deprecated inputs and include migration guidance naming what to use instead: entered. _Effort: small._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, children, refName, enter, enterFrom, enterTo, entered, leave, leaveFrom, leaveTo, beforeEnter, afterEnter, beforeLeave, afterLeave, transition, appear, show. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Error containment.** Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. _Effort: medium._
- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 11 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: beforeEnter (event), afterEnter (event), beforeLeave (event), afterLeave (event). _Effort: large._
- **Input count.** The component takes 17 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 53. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **File size.** The component is 479 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix this error. This does not affect the score. _Effort: medium._
  - `transition.tsx:416`: React Hook useEffect has missing dependencies: 'start', and 'end'
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 5 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 34425 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["InternalTransitionChild"] --> c["Transition"]
  p1["NestingContext.Provider"] --> c
  p2["OpenClosedProvider"] --> c
  p3["TransitionContext.Provider"] --> c
  c --> u0["App · playground-react"]
  c --> u1["App · playground-react"]
  c --> u2["App · playground-react"]
  c --> u3["App · playground-react"]
  c --> u4["AppearExample"]
  c --> u5["Dialog"]
  c --> u6["Example"]
  c --> u7["Home · playground-react"]
  c --> u8["Home · playground-react"]
  c --> u9["Home · playground-react"]
  c --> u10["9 more"]
```

**Components built on Transition**

- [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md)
- [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md)
- [App · playground-react](playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md)
- [App · playground-react](playground-react-transitions-full-page-examples-layout-with-sidebar-07624f9d-app.md)
- [AppearExample](playground-react-appearexample.md)
- [Dialog](headlessui-react-dialog.md)
- [Example](playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md)
- [Home · playground-react](playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md)
- [Home · playground-react](playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md)
- [Home · playground-react](playground-react-page-examples-dialog-scrollable-page-with-dialog-eef25832-home.md)

<details>
<summary>9 more</summary>

- [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md)
- [Home · playground-react](playground-react-page-examples-transitions-component-examples-modal-1ea94244-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md)
- [Home · playground-react](playground-react-playgrounds-react-page-examples-popover-popover-home.md)
- [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md)
- [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md)
- [Shell](playground-react-shell.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Transition
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Transition: [0.93, 0.50] radius: 8, color: #1a7f37
    A: [0.14, 0.57]
    Affix: [0.14, 0.45]
    Ai: [0.14, 0.81]
    AlertDescription: [0.14, 0.28]
    AlertDialog: [0.14, 0.54]
    AlertDialog.Body: [0.14, 0.67]
    AlertDialogProvider: [0.14, 0.76]
    AnimatedButtons: [0.14, 0.40]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Affix](../rhodist-pilot-naive-ui/naive-ui-affix.md) | naive-ui | Vue | 65.7 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [Ai](../rhodist-pilot-spark-android/spark-ai.md) | spark | Jetpack Compose | 87.0 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDescription](../rhodist-pilot-bits-ui/docs-alertdescription.md) | docs | Svelte | 55.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog](../rhodist-pilot-primitives/radix-ui-react-alert-dialog-alertdialog.md) | @radix-ui/react-alert-dialog | React | 70.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialog.Body](../rhodist-pilot-spark-web/spark-ui-components-alertdialog-body.md) | @spark-ui/components | React | 78.6 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AlertDialogProvider](../rhodist-pilot-spark-web/spark-ui-components-alertdialogprovider.md) | @spark-ui/components | React | 83.8 | Both can show content, and have room for content. | Not found in either: what it is for. |
| [AnimatedButtons](../rhodist-pilot-spark-web/spark-animatedbuttons.md) | spark | React | 62.4 | Both can show content, and have room for content. | Not found in either: what it is for. |
