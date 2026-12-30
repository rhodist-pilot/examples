---
name: Spinner
repository: vendor/ui-kit
source: src/Spinner.tsx
framework: React
written or installed: installed
author: ui@vendor.example
score: 85.26
findings:
  - component description
  - composed content
  - element access
  - labels from page
  - semantic elements
  - style overrides
very similar components: none
component version: 1.4.2
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Spinner

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Spinner
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Spinner"]{0.6667, 1.0000, 0.8000, 0.5714, 1.0000, 1.0000, 1.0000, 1.0000, 0.3750, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Style overrides.** Teams can't adjust how the component looks without editing its code. Accept a class name, a style or a theme override. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._

#### Accessibility

- **Labels from the page.** A label the page gives this component doesn't reach the part screen readers announce. Pass the page's label to the element with the component's role, or accept a label as an input. _Effort: medium._
- **Built-in elements.** Some parts are generic containers made to act like a built-in element, such as a button or a heading. Use the built-in element instead. _Effort: medium._

#### API Design

- **Element access.** Teams can't reach the component's main element to measure, focus or animate it. Forward a reference to that element. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Spinner
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Spinner: [0.93, 0.50] radius: 8, color: #1a7f37
    WaSpinner: [0.61, 0.24]
    ProgressRoot: [0.39, 0.56]
    WaProgressBar: [0.38, 0.32]
    Progress: [0.36, 0.42]
    CommandLoading: [0.35, 0.21]
    WaProgressRing: [0.31, 0.31]
    CloseIcon: [0.29, 0.36]
    CircularProgressIndicator: [0.29, 0.42]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [WaSpinner](../rhodist-pilot-webawesome/awesome-me-webawesome-waspinner.md) | @awesome.me/webawesome | Lit | 69.7 | Both are progress bars. Both have a progress bar that can carry a label. | Only this one has an icon that can be hidden and draw a picture. |
| [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) | @base-ui/react | React | 88.6 | Both are progress bars. Both have a progress bar that can carry a label. | Only this one has an icon that can be hidden and draw a picture. Only ProgressRoot has a progress bar that can describe its value in words, show content and keep a value within limits. |
| [WaProgressBar](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressbar.md) | @awesome.me/webawesome | Lit | 74.5 | Both are progress bars. Both have a progress bar that can carry a label. | Only this one has an icon that can be hidden and draw a picture. Only WaProgressBar has a progress bar that can keep a value within limits and hold a value, and has room for content in a progress bar. |
| [Progress](../rhodist-pilot-spark-web/spark-ui-components-progress.md) | @spark-ui/components | React | 80.5 | Both are progress bars. Both have a progress bar that can carry a label. | Only this one has an icon that can be hidden and draw a picture. Only Progress has a progress bar that can describe its value in words, show content and keep a value within limits. |
| [CommandLoading](../rhodist-pilot-bits-ui/bits-ui-commandloading.md) | bits-ui | Svelte | 67.6 | Both are progress bars. Both have a progress bar that can carry a label. | Only this one has an icon that can be hidden and draw a picture. Only CommandLoading has a progress bar that can show content, keep a value within limits and hold a value. |
| [WaProgressRing](../rhodist-pilot-webawesome/awesome-me-webawesome-waprogressring.md) | @awesome.me/webawesome | Lit | 73.8 | Both are progress bars. Both have a progress bar that can carry a label. | Only this one has an icon that can be hidden and draw a picture. Only WaProgressRing has a progress bar that can carry a description, show content and keep a value within limits. |
| [CloseIcon](../wobsoriano-svelte-sonner/svelte-sonner-closeicon.md) | svelte-sonner | Svelte | 76.9 | Both have an icon that can be hidden and draw a picture. | Only this one has a progress bar that can carry a label. Not found in CloseIcon: what it is for and what it is made of. |
| [CircularProgressIndicator](../compose-material3/material3-circularprogressindicator.md) | material3 | Jetpack Compose | 80.4 | Both are progress bars. Both have a progress bar. | Only this one has a progress bar that can carry a label, and has an icon that can be hidden and draw a picture. |

## What could not be checked

- **Tests exist, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
