---
name: ProgressTracker.Step
repository: rhodist-pilot/spark-web
source: packages/components/src/progress-tracker/ProgressTrackerStep.tsx
framework: React
written or installed: written
owner: none
score: 83.65
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - input documentation
  - required input defaults
  - small dependency tree
  - tree shakability
  - typed inputs
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ProgressTracker.Step

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressTracker.Step
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ProgressTracker.Step"]{1.0000, 1.0000, 0.6667, 0.5625, 0.8000, 0.1667, 1.0000, 0.8819, 1.0000, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: disabled, children, aria-label, className, ref. Say what each one controls, which values it accepts and its default. _Effort: small._

#### API Design

- **Typed inputs.** Inputs that don't say what kind of value they accept: disabled, children, aria-label, className, ref. Add a type to each one. _Effort: medium._

#### Resilience & Error Handling

- **Required inputs left out.** The component could break without these required inputs, and nothing warns that they're missing: aria-label, className, ref. Show a fallback when one is missing, or declare its type. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ProgressTrackerStepContext"] --> c["ProgressTracker.Step"]
  p1["ProgressTrackerStepIndicator"] --> c
  c --> u0["A11yProgressTracker"]
```

**Components built on ProgressTracker.Step**

- [A11yProgressTracker](spark-a11yprogresstracker.md)

## Similarity

```mermaid
quadrantChart
    title ProgressTracker.Step
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressTracker.Step: [0.93, 0.50] radius: 8, color: #1a7f37
    NzPaginationItem: [0.45, 0.40]
    A11yProgressTracker: [0.44, 0.10]
    ListItem: [0.43, 0.47]
    WaStep: [0.43, 0.43]
    BreadcrumbItem: [0.37, 0.37]
    DateRangePopup: [0.37, 0.34]
    Toast: [0.36, 0.27]
    RepeatableIconButton: [0.34, 0.37]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [NzPaginationItem](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nzpaginationitem.md) | ng-zorro-antd | Angular | 77.8 | Both are list items. Both can be pressed, have a button that can carry a label and be disabled, and have a button in a list item. | Only this one has a list item that can mark the current item, has a button that can be pressed, and has room for content in a button. Only NzPaginationItem has a list item that can carry a label, be pressed and show content. |
| [A11yProgressTracker](spark-a11yprogresstracker.md) | spark | React | 59.7 | Both have a list item that can mark the current item, and have a button that can carry a label, be disabled and be pressed. | This one is a list item and A11yProgressTracker is a region. Only this one has room for content in a button. Only A11yProgressTracker has a list that can show content, and has text that can be hidden and show content. |
| [ListItem](../rhodist-pilot-ant-design/antd-components-transfer-listitem-listitem.md) | antd | React | 81.8 | Both are list items. Both have a button that can carry a label, be disabled and be pressed, and have a button in a list item. | Only this one has a list item that can mark the current item, and has room for content in a button. Only ListItem has a list item that can carry a label, and has text that can react to hover and be pressed. |
| [WaStep](../rhodist-pilot-webawesome/awesome-me-webawesome-wastep.md) | @awesome.me/webawesome | Lit | 79.6 | Both are list items. Both have a list item that can mark the current item, have a button that can be disabled, and have a button in a list item. | Only this one has a button that can carry a label and be pressed, and has room for content in a button. Only WaStep has a list item that can show that it is busy, has a button that can mark the current item, and has text that can be hidden. |
| [BreadcrumbItem](../rhodist-pilot-naive-ui/naive-ui-breadcrumbitem.md) | naive-ui | Vue | 76.1 | Both are list items. Both can mark the current item, be pressed and appear only sometimes, and have a list item. | Only this one has a button that can carry a label and be disabled, and has room for content in a button. Only BreadcrumbItem can go somewhere, and has text that can be hidden and show content. |
| [DateRangePopup](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-daterangepopup.md) | ng-zorro-antd | Angular | 74.3 | Both are list items. Both have a button that can carry a label, be disabled and be pressed, and have a button in a list item. | Only this one has a list item that can mark the current item. Only DateRangePopup has a list item that can react to hover and be pressed, and has a list that can show content. |
| [Toast](../wobsoriano-svelte-sonner/svelte-sonner-toast.md) | svelte-sonner | Svelte | 69.7 | Both are list items. Both have a button that can carry a label and be pressed, and have a button in a list item and a list item. | Only this one has a list item that can mark the current item, and has a button that can be disabled. Only Toast has a list item that can announce changes, take drag and drop and take focus. |
| [RepeatableIconButton](../rhodist-pilot-spark-android/spark-repeatableiconbutton.md) | spark | Jetpack Compose | 75.8 | Both have a button that can carry a label, be disabled and be pressed. | This one is a list item and RepeatableIconButton is a button. Only this one can appear only sometimes, has a list item that can mark the current item, and has a button in a list item. |
