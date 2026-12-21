---
name: ExtendedFloatingActionButton
repository: compose/material3
source: commonMain/androidx/compose/material3/FloatingActionButton.kt
framework: Jetpack Compose
written or installed: installed
owner: none
score: 83.62
findings:
  - component description
  - few hardcoded values
  - few runtime dependencies
  - few todos
  - input defaults
  - input naming
  - loading state handling
  - no dead code
  - small files
  - spacing tokens
  - theme compatibility
  - tree shakability
very similar components: none
component version: 1.4.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# ExtendedFloatingActionButton

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title ExtendedFloatingActionButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ExtendedFloatingActionButton"]{1.0000, 0.7947, 0.8889, 0.5714, 0.5477, 0.6811, 1.0000, 1.0000, 0.7500, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Testing.

### Findings

#### Performance

- **Runtime dependencies.** The component declares 7 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Tree-shakability.** A consumer cannot take only the parts of this package it uses: it is published as a module consumers can import from. Publish it so the build can leave the rest behind. _Effort: medium._

#### Documentation

- **Component description.** Expand the component description: describe its purpose, primary use cases and key behaviors, not just its name. _Effort: small._

#### Code Quality

- **Deferred work.** Resolve or file issues for the 6 TODO/FIXME/HACK comments. Deferred work belongs in the issue tracker, not the source. _Effort: small._
- **Dead code.** Remove the 18 pieces of dead code — statements that can never run, and private declarations nothing uses. _Effort: small._
- **File size.** The component is 548 lines long. Extract sub-components, hooks, or utilities to keep each file focused. _Effort: medium._

#### Resilience & Error Handling

- **Loading state.** Handle the loading state explicitly, so users know content is on its way. _Effort: medium._

#### Design Token Compliance

- **Theme compatibility.** Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. _Effort: medium._
- **Spacing tokens.** Replace hardcoded spacing values (margin, padding, gap) with spacing tokens. Consistent spacing creates visual rhythm across the system. _Effort: small._
- **Hardcoded values.** Reduce the total hardcoded style values (1 found). Each one is a value that cannot respond to a token change. _Effort: small._

#### API Design

- **Input naming.** Rename inputs to follow the org's conventions: content (slot). _Effort: large._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title ExtendedFloatingActionButton
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    ExtendedFloatingActionButton: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonSlottable · repo/ssr-testing: [0.71, 0.09]
    ButtonSlottable · repo/ssr-testing: [0.71, 0.09]
    CollapsibleReplacementTest: [0.71, 0.27]
    ButtonMainUIView: [0.69, 0.47]
    NzTextCopy: [0.69, 0.27]
    ProgressTrackerAccessibilityUIControl: [0.69, 0.36]
    SparkUICard: [0.69, 0.42]
    TouchOutsideStopPropagationTest: [0.69, 0.33]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-client-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both can show content, have a button that can be pressed, and have room for content in a button. | Only ButtonSlottable · @repo/ssr-testing has text in a button. |
| [ButtonSlottable · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-server-buttonslottable.md) | @repo/ssr-testing | React | 58.9 | Both are buttons. Both can show content, have a button that can be pressed, and have room for content in a button. | Only ButtonSlottable · @repo/ssr-testing has text in a button. |
| [CollapsibleReplacementTest](../rhodist-pilot-bits-ui/tests-collapsiblereplacementtest.md) | tests | Svelte | 69.9 | Both are buttons. Both can show content, and have a button that can be pressed. | Only this one has room for content in a button. |
| [ButtonMainUIView](../rhodist-pilot-spark-ios/spark-buttonmainuiview.md) | Spark | UIKit | 81.7 | Both are buttons. Both have a button that can be pressed. | Only this one can show content, and has room for content in a button. |
| [NzTextCopy](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztextcopy.md) | ng-zorro-antd | Angular | 69.7 | Both are buttons. Both have a button that can be pressed. | Only this one can show content, and has room for content in a button. |
| [ProgressTrackerAccessibilityUIControl](../rhodist-pilot-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) | Spark | UIKit | 75.4 | Both are buttons. Both have a button that can be pressed. | Only this one can show content, and has room for content in a button. |
| [SparkUICard](../rhodist-pilot-spark-ios/spark-sparkuicard.md) | Spark | UIKit | 78.7 | Both are buttons. Both have a button that can be pressed. | Only this one can show content, and has room for content in a button. |
| [TouchOutsideStopPropagationTest](../rhodist-pilot-bits-ui/tests-touchoutsidestoppropagationtest.md) | tests | Svelte | 73.6 | Both are buttons. Both have a button that can be pressed. | Only this one can show content, and has room for content in a button. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
