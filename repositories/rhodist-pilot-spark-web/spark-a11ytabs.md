---
name: A11yTabs
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Tabs.tsx
framework: React
written or installed: written
owner: none
score: 54.61
findings:
  - component description
  - composed content
  - edge case coverage
  - element access
  - few runtime dependencies
  - import hygiene
  - license compatibility
  - small dependency tree
  - style overrides
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# A11yTabs

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yTabs
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yTabs"]{1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** Wrap the 6 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._
- **Style overrides.** Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 372.3 KB of code from outside its repository, most of it from @base-ui/react, @floating-ui/core, @floating-ui/dom. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._

#### Dependencies

- **License compatibility.** Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). _Effort: large._
- **Dependency tree size.** The resolved dependency tree contains 43 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 5 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ConversationFill"] --> c["A11yTabs"]
  p1["FireFill"] --> c
  p2["Icon"] --> c
  p3["MailFill"] --> c
  p4["Tabs"] --> c
  p5["Tabs.Content"] --> c
  p6["Tabs.List"] --> c
  p7["Tabs.Trigger"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yTabs
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yTabs: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yPopover: [0.51, 0.58]
    A11yIconButton: [0.49, 0.63]
    OneSlidePerMove: [0.48, 0.66]
    TwoSlidesPerPage: [0.48, 0.66]
    A11yCollapsible: [0.47, 0.59]
    A11yButton: [0.46, 0.58]
    A11yAlertDialog: [0.46, 0.58]
    A11yDrawer: [0.45, 0.58]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yPopover](spark-a11ypopover.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a tab that can react to focus and control another part, and has a tab panel that can take focus. Only A11yPopover has a region that can show content, and has room for content in a region and room for content in a button. |
| [A11yIconButton](spark-a11yiconbutton.md) | spark | React | 62.5 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a tab that can react to focus and control another part, and has a tab panel that can take focus. Only A11yIconButton has room for content in a button. |
| [OneSlidePerMove](spark-oneslidepermove.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a tab that can react to focus and control another part, and has a tab panel that can take focus. Only OneSlidePerMove has a region that can show content, has a button that can carry a label, and has room for content in a button. |
| [TwoSlidesPerPage](spark-twoslidesperpage.md) | spark | React | 64.0 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a tab that can react to focus and control another part, and has a tab panel that can take focus. Only TwoSlidesPerPage has a region that can show content, has a button that can carry a label, and has room for content in a button. |
| [A11yCollapsible](spark-a11ycollapsible.md) | spark | React | 59.7 | Both are regions. Both can control another part, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has a tab that can react to focus and control another part, and has a tab panel that can take focus. Only A11yCollapsible has a button that can control another part and open and close, and has room for content in a button. |
| [A11yButton](spark-a11ybutton.md) | spark | React | 59.7 | Both are regions. Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a tab that can react to focus, and has a tab panel that can show content and take focus. Only A11yButton has room for content in a button. |
| [A11yAlertDialog](spark-a11yalertdialog.md) | spark | React | 59.7 | Both are regions. Both can control another part, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has a tab that can react to focus and control another part, and has a tab panel that can take focus. Only A11yAlertDialog has an alert dialog that can show content, has text that can control another part, and has a region that can show content. |
| [A11yDrawer](spark-a11ydrawer.md) | spark | React | 59.7 | Both are regions. Both can control another part, and have a button that can announce changes, show that it is busy and be disabled. | Only this one has a tab that can react to focus and control another part, and has a tab panel that can take focus. Only A11yDrawer has text that can control another part, has a dialog that can show content, and has a region that can show content. |
