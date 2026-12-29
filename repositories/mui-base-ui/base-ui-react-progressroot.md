---
name: ProgressRoot
repository: mui/base-ui
source: progress/root/ProgressRoot.mjs
framework: React
written or installed: installed
author: MUI Team
score: 88.64
findings:
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - semantic elements
very similar components:
  - Progress · @radix-ui/react-progress
  - Progress · @spark-ui/components
component version: 1.9.0
contract version: 0.1.0
rhodist version: source-104857db1256
---

# ProgressRoot

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ProgressRoot
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["ProgressRoot"]{0.7500, 1.0000, 0.8537, 0.9481, 0.8572, 0.9167, 1.0000, 0.4000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 6 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input count.** The component takes 11 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Performance

- **Runtime dependencies.** The component needs 5 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._

#### Code Quality

- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Coding rules.** The code breaks the organization's coding rules, with 3 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `ProgressRoot.mjs:26`: Variable 'render' is declared but never used. Unused variables should start with a '\_'.
  - `ProgressRoot.mjs:27`: Variable 'className' is declared but never used. Unused variables should start with a '\_'.
  - `ProgressRoot.mjs:29`: Variable 'style' is declared but never used. Unused variables should start with a '\_'.

#### Documentation

- **Input documentation.** Undocumented inputs: children. Say what each one controls, which values it accepts and its default. _Effort: small._

### Impact

```mermaid
flowchart LR
  p0["ProgressRootContext.Provider"] --> c["ProgressRoot"]
  c --> u0["Progress"]
```

**Components built on ProgressRoot**

- [Progress](../rhodist-pilot-spark-web/spark-ui-components-progress.md)

## Similarity

```mermaid
quadrantChart
    title ProgressRoot
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ProgressRoot: [0.93, 0.50] radius: 8, color: #1a7f37
    Progress · spark-ui/components: [0.86, 0.36]
    Progress · radix-ui/react-progress: [0.78, 0.38]
    CommandLoading: [0.66, 0.15]
    A11yProgress: [0.62, 0.03]
    WaProgressBar: [0.59, 0.26]
    WaProgressRing: [0.57, 0.25]
    Progress · bits-ui: [0.56, 0.17]
    ProgressIcon: [0.48, 0.34]
```

The most similar is Progress · @spark-ui/components. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Progress · @spark-ui/components](../rhodist-pilot-spark-web/spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both are progress bars. Both have a progress bar that can describe its value in words, show content, carry a label and keep a value within limits. | Only Progress · @spark-ui/components has room for content. |
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both have a progress bar that can describe its value in words, show content, keep a value within limits and hold a value. | Only this one has a progress bar that can carry a label. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words. Only CommandLoading can appear only sometimes, and has room for content in a progress bar and room for content. |
| [A11yProgress](../rhodist-pilot-spark-web/spark-a11yprogress.md) | spark | React | 59.7 | Both have a progress bar that can describe its value in words, show content, carry a label and keep a value within limits. | This one is a progress bar and A11yProgress is a region. Only A11yProgress has a progress bar in a region, room for content in a region and text in a region. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both have a progress bar that can carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words and show content. Only WaProgressBar can appear only sometimes, and has room for content in a progress bar. |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both have a progress bar that can show content, carry a label, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words. Only WaProgressRing has a progress bar that can carry a description, and has an icon in a progress bar and room for content in a progress bar. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both have a progress bar that can show content, keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words and carry a label. Only Progress · bits-ui can appear only sometimes, and has room for content in a progress bar and room for content. |
| [ProgressIcon](../rhodist-pilot-ant-design/antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has a progress bar that can describe its value in words, show content and carry a label. Only ProgressIcon has a progress bar that can draw a picture, and has room for content. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
