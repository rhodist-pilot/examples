---
name: Progress
repository: rhodist-pilot/spark-web
source: packages/components/src/progress/Progress.tsx
framework: React
written or installed: written
owner: none
score: 80.52
findings:
  - controlled uncontrolled support
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - interaction tests
  - no debug output
  - null tolerance
  - small dependency tree
  - tree shakability
  - visual regression baseline
very similar components:
  - Progress · @radix-ui/react-progress
  - ProgressRoot
component version: 18.3.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Progress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Progress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Progress"]{1.0000, 1.0000, 0.7429, 0.8125, 0.5385, 0.1667, 0.7500, 0.8819, 1.0000, 0.5000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Performance

- **Runtime dependencies.** The component needs 18 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Interaction tests.** Few or no tests use the component the way a person would. Add tests that click, type and move around with the keyboard. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### API Design

- **State control.** Teams can't choose whether they or the component keep track of its state. Support both: a value with a change event, and an optional starting value. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 12 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Debug leftovers.** The component contains 1 debugging statement left over from development. Remove it. _Effort: small._
- **Import structure.** The code has 3 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `Progress.stories.tsx:32`: Expected expression to be used
  - `Progress.stories.tsx:37`: Expected expression to be used
  - `Progress.stories.tsx:96`: Missing "key" prop for element in iterator.
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Undocumented inputs: shape, ref, className, value, max, min, intent, getAriaValueText, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Dependencies

- **Dependency tree size.** Installing the component brings in 115 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._
- **Supported versions.** The component doesn't support the installed version of these packages: react, react-dom, tailwindcss. Update the versions it says it supports. This does not affect the score. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["BaseProgress.Root"] --> c["Progress"]
  p1["ProgressContext"] --> c
  c --> u0["A11yProgress"]
  c --> u1["FileUpload.AcceptedFile"]
```

**Components built on Progress**

- [A11yProgress](spark-a11yprogress.md)
- [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md)

## Similarity

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Progress · spark-ui/components: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressRoot: [0.86, 0.64]
    Progress · radix-ui/react-progress: [0.75, 0.52]
    CommandLoading: [0.68, 0.28]
    A11yProgress: [0.62, 0.15]
    WaProgressBar: [0.58, 0.40]
    Progress · bits-ui: [0.57, 0.31]
    WaProgressRing: [0.56, 0.39]
    ProgressIcon: [0.51, 0.48]
```

The most similar is ProgressRoot. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar that can describe its value in words, show content, carry a label and keep a value within limits. | Only this one has room for content. |
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both have a progress bar that can describe its value in words, show content, keep a value within limits and hold a value. | Only this one has a progress bar that can carry a label, and has room for content. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words. Only CommandLoading can appear only sometimes, and has room for content in a progress bar. |
| [A11yProgress](spark-a11yprogress.md) | spark | React | 59.7 | Both have a progress bar that can describe its value in words, show content, carry a label and keep a value within limits. | This one is a progress bar and A11yProgress is a region. Only this one has room for content. Only A11yProgress has a progress bar in a region, room for content in a region and text in a region. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both have a progress bar that can carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words and show content, and has room for content. Only WaProgressBar can appear only sometimes, and has room for content in a progress bar. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words and carry a label. Only Progress · bits-ui can appear only sometimes, and has room for content in a progress bar. |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words, and has room for content. Only WaProgressRing has a progress bar that can carry a description, and has an icon in a progress bar and room for content in a progress bar. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content. | Only this one has a progress bar that can describe its value in words, show content and carry a label. Only ProgressIcon has a progress bar that can draw a picture. |
