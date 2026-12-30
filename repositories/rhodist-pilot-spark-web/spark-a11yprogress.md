---
name: A11yProgress
repository: rhodist-pilot/spark-web
source: e2e/a11y/pages/Progress.tsx
framework: React
written or installed: written
owner: none
score: 59.71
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
rhodist version: source-253f0ffe9790
---

# A11yProgress

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title A11yProgress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yProgress"]{1.0000, 1.0000, 0.5000, 0.3000, 0.0000, 0.4286, 0.9167, 0.6486, 0.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Internationalization

- **Translatable text.** The component has 2 pieces of text that can't be translated. Use the organization's translation function, or accept the text as an input. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Tests exist.** The component has no tests, so a change could break it unnoticed. Add a test file for it. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 7 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 42.2 KB of code from outside its repository, mostly from @base-ui/react, @base-ui/utils, class-variance-authority. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

#### Dependencies

- **Licenses.** Packages whose license the organization doesn't allow: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). Replace them. _Effort: large._
- **Dependency tree size.** Installing the component brings in 43 packages, all to be kept secure and up to date. Choose dependencies that bring in fewer. _Effort: large._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["Progress"] --> c["A11yProgress"]
  p1["Progress.Label"] --> c
  p2["Progress.Track"] --> c
```

## Similarity

```mermaid
quadrantChart
    title A11yProgress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    A11yProgress: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressRoot: [0.62, 0.97]
    Progress · spark-ui/components: [0.62, 0.85]
    Progress · radix-ui/react-progress: [0.51, 0.87]
    CommandLoading: [0.45, 0.63]
    WaProgressBar: [0.37, 0.75]
    WaProgressRing: [0.37, 0.73]
    Progress · bits-ui: [0.34, 0.66]
    FileUpload.AcceptedFile: [0.32, 0.87]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both have a progress bar that can describe its value in words, show content, carry a label and keep a value within limits. | This one is a region and ProgressRoot is a progress bar. Only this one has a progress bar in a region, room for content in a region and text in a region. |
| [Progress · @spark-ui/components](spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both have a progress bar that can describe its value in words, show content, carry a label and keep a value within limits. | This one is a region and Progress · @spark-ui/components is a progress bar. Only this one has a progress bar in a region, room for content in a region and text in a region. Only Progress · @spark-ui/components has room for content. |
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both have a progress bar that can describe its value in words, show content, keep a value within limits and hold a value. | This one is a region and Progress · @radix-ui/react-progress is a progress bar. Only this one has a progress bar that can carry a label, and has a progress bar in a region and room for content in a region. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | This one is a region and CommandLoading is a progress bar. Only this one has a progress bar that can describe its value in words, and has a progress bar in a region and room for content in a region. Only CommandLoading can appear only sometimes, and has room for content in a progress bar and room for content. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both have a progress bar that can carry a label, keep a value within limits and hold a value. | This one is a region and WaProgressBar is a progress bar. Only this one has a progress bar that can describe its value in words and show content, and has a progress bar in a region. Only WaProgressBar can appear only sometimes, and has room for content in a progress bar. |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | This one is a region and WaProgressRing is a progress bar. Only this one has a progress bar that can describe its value in words, and has a progress bar in a region and room for content in a region. Only WaProgressRing has a progress bar that can carry a description, and has an icon in a progress bar and room for content in a progress bar. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both have a progress bar that can show content, keep a value within limits and hold a value. | This one is a region and Progress · bits-ui is a progress bar. Only this one has a progress bar that can describe its value in words and carry a label, and has a progress bar in a region. Only Progress · bits-ui can appear only sometimes, and has room for content in a progress bar and room for content. |
| [FileUpload.AcceptedFile](spark-ui-components-fileupload-acceptedfile.md) | @spark-ui/components | React | 81.7 | Both have a progress bar that can describe its value in words, show content, carry a label and keep a value within limits. | This one is a region and FileUpload.AcceptedFile is a list item. Only this one has a progress bar in a region, room for content in a region and text in a region. Only FileUpload.AcceptedFile has a button that can announce changes, show that it is busy and be disabled. |
