---
name: Mounted
repository: rhodist-pilot/bits-ui
source: packages/bits-ui/src/lib/bits/utilities/mounted.svelte
framework: Svelte
written or installed: written
author: Hunter Johnston
score: 73.05
findings:
  - component description
  - composed content
  - controlled uncontrolled support
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - input documentation
  - interaction tests
  - state coverage
  - style overrides
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 2.22.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# Mounted

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Mounted
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Mounted"]{1.0000, 0.7857, 0.0714, 0.5385, 0.7857, 0.9167, 1.0000, 1.0000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization.

### Findings

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: mounted, onMountedChange. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._
- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 6 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 0.2 KB of code from outside its repository, mostly from svelte-toolbelt. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  c["Mounted"] --> u0["LinkPreviewContent"]
  c --> u1["LinkPreviewContentStatic"]
  c --> u2["NavigationMenuContent"]
  c --> u3["NavigationMenuList"]
  c --> u4["NavigationMenuTrigger"]
  c --> u5["NavigationMenuViewport"]
  c --> u6["SelectItem"]
  c --> u7["SelectScrollDownButton"]
  c --> u8["SelectScrollUpButton"]
```

**Components built on Mounted**

- [LinkPreviewContent](bits-ui-linkpreviewcontent.md)
- [LinkPreviewContentStatic](bits-ui-linkpreviewcontentstatic.md)
- [NavigationMenuContent](bits-ui-navigationmenucontent.md)
- [NavigationMenuList](bits-ui-navigationmenulist.md)
- [NavigationMenuTrigger](bits-ui-navigationmenutrigger.md)
- [NavigationMenuViewport](bits-ui-navigationmenuviewport.md)
- [SelectItem](bits-ui-selectitem.md)
- [SelectScrollDownButton](bits-ui-selectscrolldownbutton.md)
- [SelectScrollUpButton](bits-ui-selectscrollupbutton.md)

## Similarity

```mermaid
quadrantChart
    title Mounted
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Mounted: [0.93, 0.50] radius: 8, color: #1a7f37
    A · docs: [0.03, 0.34]
    A · naive-ui: [0.03, 0.49]
    A11yAccordion: [0.03, 0.28]
    A11yAlertDialog: [0.03, 0.28]
    A11yAvatar: [0.03, 0.23]
    A11yBadge: [0.03, 0.28]
    A11yBreadcrumb: [0.03, 0.28]
    A11yButton: [0.03, 0.28]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A · docs](docs-a.md) | docs | Svelte | 63.6 | — | Only A · docs has a link that can open somewhere else, show content and go somewhere. Not found in this one: what it is for and what it is made of. |
| [A · naive-ui](../rhodist-pilot-naive-ui/naive-ui-a.md) | naive-ui | Vue | 72.4 | — | Only A · naive-ui can show content. Not found in this one: what it is for and what it is made of. Not found in A · naive-ui: what it is for. |
| [A11yAccordion](../rhodist-pilot-spark-web/spark-a11yaccordion.md) | spark | React | 59.7 | — | Only A11yAccordion has a region that can carry a label, and has a button that can control another part and open and close. Not found in this one: what it is for and what it is made of. |
| [A11yAlertDialog](../rhodist-pilot-spark-web/spark-a11yalertdialog.md) | spark | React | 59.7 | — | Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yAvatar](../rhodist-pilot-spark-web/spark-a11yavatar.md) | spark | React | 56.8 | — | Only A11yAvatar has a status that can carry a label and show content, and has an image that can be hidden. Not found in this one: what it is for and what it is made of. |
| [A11yBadge](../rhodist-pilot-spark-web/spark-a11ybadge.md) | spark | React | 59.7 | — | Only A11yBadge has a status that can carry a label and show content, and has a button that can announce changes. Not found in this one: what it is for and what it is made of. |
| [A11yBreadcrumb](../rhodist-pilot-spark-web/spark-a11ybreadcrumb.md) | spark | React | 59.7 | — | Only A11yBreadcrumb has a link that can mark the current item, has a navigation that can carry a label, and has a list that can show content. Not found in this one: what it is for and what it is made of. |
| [A11yButton](../rhodist-pilot-spark-web/spark-a11ybutton.md) | spark | React | 59.7 | — | Only A11yButton has a button that can announce changes, show that it is busy and be disabled. Not found in this one: what it is for and what it is made of. |
