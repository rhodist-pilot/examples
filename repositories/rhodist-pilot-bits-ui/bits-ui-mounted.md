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
rhodist version: source-28849daf2d67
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

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: mounted, onMountedChange. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._

#### Performance

- **Runtime dependencies.** The component declares 6 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 0.2 KB of code from outside its repository, most of it from svelte-toolbelt. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the deep import with imports from package entry points, which survive internal restructuring. _Effort: small._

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
