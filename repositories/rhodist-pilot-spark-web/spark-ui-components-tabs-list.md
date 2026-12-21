---
name: Tabs.List
repository: rhodist-pilot/spark-web
source: packages/components/src/tabs/TabsList.tsx
framework: React
written or installed: written
owner: none
score: 85.67
findings:
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components: none
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Tabs.List

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Tabs.List
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tabs.List"]{1.0000, 1.0000, 0.9286, 0.6625, 0.8308, 0.1667, 0.7542, 0.8819, 1.0000, 0.7500, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._
- **Bundle size.** The raw bundle is 34660 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children, ref, className. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the optional input consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 23. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `TabsList.tsx:69`: Calling setState synchronously within an effect can trigger cascading renders
  - `TabsList.tsx:102`: Invalid `removeEventListener` call.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Testing

- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._
- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, boundary. _Effort: medium._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["ArrowVerticalLeft"] --> c["Tabs.List"]
  p1["ArrowVerticalRight"] --> c
  p2["BaseTabs.List"] --> c
  p3["Button"] --> c
  p4["Icon"] --> c
  c --> u0["A11yTabs"]
```

**Components built on Tabs.List**

- [A11yTabs](spark-a11ytabs.md)

## Similarity

```mermaid
quadrantChart
    title Tabs.List
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Tabs.List: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yButton: [0.68, 0.07]
    Button: [0.67, 0.50]
    Carousel.NextButton: [0.66, 0.40]
    Carousel.PrevButton: [0.66, 0.40]
    Combobox.Disclosure: [0.66, 0.44]
    FileUpload.ItemDeleteTrigger: [0.66, 0.42]
    FileUpload.RejectedFileDeleteTrigger: [0.66, 0.42]
    ScrollingList.NextButton: [0.66, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [A11yButton](spark-a11ybutton.md) | spark | React | 59.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has a button. Only A11yButton has a button in a region, a region and room for content in a button. Not found in this one: what it is for. |
| [Button](spark-ui-components-button.md) | @spark-ui/components | React | 85.5 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon that can show content, and has an icon in a button and text in a button. Only Button has room for content in a button. Not found in this one: what it is for. |
| [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md) | @spark-ui/components | React | 79.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only Carousel.NextButton has room for content in a button, text and an icon. Not found in this one: what it is for. |
| [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) | @spark-ui/components | React | 79.7 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only Carousel.PrevButton has room for content in a button, text and an icon. Not found in this one: what it is for. |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | @spark-ui/components | React | 82.2 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only Combobox.Disclosure has room for content in a button, text and an icon. Not found in this one: what it is for. |
| [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md) | @spark-ui/components | React | 80.8 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only FileUpload.ItemDeleteTrigger has room for content in a button, text and an icon. Not found in this one: what it is for. |
| [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) | @spark-ui/components | React | 80.8 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only FileUpload.RejectedFileDeleteTrigger has room for content in a button, text and an icon. Not found in this one: what it is for. |
| [ScrollingList.NextButton](spark-ui-components-scrollinglist-nextbutton.md) | @spark-ui/components | React | 78.2 | Both have a button that can announce changes, show that it is busy, be disabled and show content. | Only this one has an icon in a button and text in a button. Only ScrollingList.NextButton has room for content in a button, text and an icon. Not found in this one: what it is for. |
