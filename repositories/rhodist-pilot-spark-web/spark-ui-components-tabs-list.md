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
rhodist version: source-253f0ffe9790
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

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Bundle size.** The component's code is 34.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: children, ref, className. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 1 optional input without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 23 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `TabsList.tsx:69`: Calling setState synchronously within an effect can trigger cascading renders
  - `TabsList.tsx:102`: Invalid `removeEventListener` call.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Testing

- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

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
