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
rhodist version: source-28849daf2d67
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

- **Runtime dependencies.** The component declares 18 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. _Effort: medium._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 6 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Interaction tests.** Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. _Effort: medium._
- **Visual regression baseline.** Create a visual regression baseline so future changes can be compared against a known-good state. _Effort: medium._

#### API Design

- **Controlled and uncontrolled state.** Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input count.** The component takes 12 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._

#### Code Quality

- **Debug leftovers.** Remove the debug artifact. Debug output pollutes the console, risks leaking information, and signals unfinished work. _Effort: small._
- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **Lint violations.** Fix these 3 errors. This does not affect the score. _Effort: medium._
  - `Progress.stories.tsx:32`: Expected expression to be used
  - `Progress.stories.tsx:37`: Expected expression to be used
  - `Progress.stories.tsx:96`: Missing "key" prop for element in iterator.
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Documentation

- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: shape, ref, className, value, max, min, intent, getAriaValueText, children. _Effort: small._

#### Dependencies

- **Dependency tree size.** The resolved dependency tree contains 115 packages. Choose dependencies with smaller trees, or inline the specific functionality needed. _Effort: large._
- **Peer dependencies.** Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. This does not affect the score. _Effort: medium._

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
