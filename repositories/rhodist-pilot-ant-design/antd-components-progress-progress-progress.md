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
rhodist version: source-42e1f44fabbe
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

- **Missing optional inputs.** Add defensive access for the 18 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 48 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Bundle size.** The raw bundle is 134743 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 20738 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 483.1 KB of code from outside its repository, most of it from @rc-component/form, @rc-component/trigger, @ant-design/cssinjs. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 26 inputs. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Input naming.** Rename inputs to follow the org's conventions: format (slot). _Effort: large._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 39. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Import hygiene.** Replace the 4 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._
- **File size.** The component is 327 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._
- **Lint violations.** Fix these 6 errors. This does not affect the score. _Effort: medium._
  - `progress.tsx:126`: React Hook useMemo has a missing dependency: 'strokeColorNotArray'
  - `progress.tsx:134`: React Hook useMemo has unnecessary dependency: strokeColor
  - `progress.tsx:137`: React Hook useMemo has a missing dependency: 'props'
  - `progress.tsx:192`: React Hook useMemo has a missing dependency: 'props'
  - `progress.tsx:225`: React Hook useMemo has unnecessary dependency: percentNumber
  - `progress.tsx:225`: React Hook useMemo has unnecessary dependency: type
- **Framework practices.** Follow the framework's recommended patterns. These rules encode hard-won knowledge about pitfalls specific to the framework. This does not affect the score. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, classNames, styles, type, percent, format, status, showInfo, strokeWidth, strokeLinecap, strokeColor, trailColor, railColor, width, success, style, gapDegree, gapPlacement, gapPosition, size, steps, percentPosition, children, rounding. _Effort: small._

#### Accessibility

- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. _Effort: medium._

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
    Progress · radix-ui/react-progress: [0.45, 0.51]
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
| [Progress · @radix-ui/react-progress](../rhodist-pilot-primitives/radix-ui-react-progress-progress.md) | @radix-ui/react-progress | React | 80.8 | Both are progress bars. Both can show content, and have a progress bar that can keep a value within limits and hold a value. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only Progress · @radix-ui/react-progress has a progress bar that can describe its value in words and show content. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both can carry a label, and have a progress bar that can keep a value within limits and hold a value. | Only this one has text that can carry a label and show content, and has text in a progress bar. Only ProgressRoot has a progress bar that can describe its value in words, show content and carry a label. |

## What could not be checked

- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
