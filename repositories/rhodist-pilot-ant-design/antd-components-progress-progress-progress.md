---
name: Progress
repository: rhodist-pilot/ant-design
source: components/progress/progress.tsx
framework: React
written or installed: written
owner: none
score: 80.54
findings:
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - input naming
  - null tolerance
  - semantic elements
  - simple functions
  - small files
very similar components: none
component version: 6.7.2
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
  curve c["Progress"]{0.8000, 1.0000, 0.6181, 0.7548, 0.8400, 0.5000, 0.6592, 1.0000, 1.0000, 0.3077, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 18 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 48 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 134.7 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 20.7 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 483.1 KB of code from outside its repository, mostly from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 26 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Input naming.** Inputs that don't follow the organization's naming convention: format (slot). Rename them to match. _Effort: large._

#### Code Quality

- **Complexity.** One function has 39 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Import structure.** The code has 4 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **File size.** The component is 327 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 6 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `progress.tsx:126`: React Hook useMemo has a missing dependency: 'strokeColorNotArray'
  - `progress.tsx:134`: React Hook useMemo has unnecessary dependency: strokeColor
  - `progress.tsx:137`: React Hook useMemo has a missing dependency: 'props'
  - `progress.tsx:192`: React Hook useMemo has a missing dependency: 'props'
  - `progress.tsx:225`: React Hook useMemo has unnecessary dependency: percentNumber
  - `progress.tsx:225`: React Hook useMemo has unnecessary dependency: type
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** The component's description is too short to say what it's for. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, rootClassName, width, style, children. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Accessibility

- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### Testing

- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

### Impact

```mermaid
flowchart LR
  p0["Circle"] --> c["Progress"]
  p1["Line"] --> c
  p2["Steps"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Progress · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    WaProgressBar: [0.61, 0.40]
    Progress · bits-ui: [0.57, 0.31]
    CommandLoading: [0.55, 0.28]
    ProgressIcon: [0.52, 0.48]
    Progress · antd: [0.51, 0.28]
    WaProgressRing: [0.46, 0.39]
    Progress · radix-ui/react-progress: [0.45, 0.52]
    ProgressRoot: [0.44, 0.63]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both can carry a label, have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only WaProgressBar has a progress bar that can carry a label. |
| [Progress · bits-ui](../rhodist-pilot-bits-ui/bits-ui-progress.md) | bits-ui | Svelte | 69.0 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only Progress · bits-ui has a progress bar that can show content, and has room for content. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both can carry a label, have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only CommandLoading has a progress bar that can show content and carry a label, and has room for content. |
| [ProgressIcon](antd-progressicon.md) | antd | React | 79.2 | Both are progress bars. Both have a progress bar that can keep a value within limits and hold a value. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only ProgressIcon has a progress bar that can draw a picture, and has room for content. |
| [Progress · antd](antd-components-spin-indicator-progress-progress.md) | antd | React | 67.3 | Both are progress bars. Both can appear only sometimes, and have a progress bar that can keep a value within limits and hold a value. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only Progress · antd has a progress bar that can draw a picture, and has a progress bar in text and text. |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both can carry a label, have a progress bar that can keep a value within limits and hold a value, and have room for content in a progress bar. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only WaProgressRing has a progress bar that can carry a description, show content and carry a label. |
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 81.7 | Both are progress bars. Both can show content, and have a progress bar that can keep a value within limits and hold a value. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only Progress · @radix-ui/react-progress has a progress bar that can describe its value in words and show content. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both can carry a label, and have a progress bar that can keep a value within limits and hold a value. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only ProgressRoot has a progress bar that can describe its value in words, show content and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
