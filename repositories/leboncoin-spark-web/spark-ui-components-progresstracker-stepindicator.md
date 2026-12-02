---
component: leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepIndicator.tsx:ProgressTracker.StepIndicator
name: ProgressTracker.StepIndicator
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 75.66
dimensions:
  accessibility: 1
  api-design: 0.6
  code-quality: 0.9474
  composition: 0.625
  dependencies: 0.6354
  documentation: 0.8125
  i18n: 0
  performance: 0.697
  resilience: 0
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-naming
  - null-tolerance
  - peer-dependency-correctness
  - small-dependency-tree
  - style-overrides
  - translatable-text
  - tree-shakability
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx:ProgressTracker.StepLabel
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectedCount
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/examples/samples/icons/IconsExamples.kt:NavigationBarItemLayout
  - acme/design-system#feature-react-wrapper/src/Badge/Badge.tsx:Badge
  - mui/base-ui#utils/FocusGuard.mjs:FocusGuard
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: dfdb42c6428a
---

# ProgressTracker.StepIndicator

[← all components](../../README.md) · 75.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ProgressTracker.StepIndicator
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ProgressTracker.StepIndicator"]{1.000, 1.000, 0.600, 0.813, 0.740, 0.697, 0.947, 0.635, 0.000, 0.000, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 6 of 7 | 81% |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 70% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: complete (slot), incomplete (slot). |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span         text from computed  ·  aria-hidden="true"
└─ Fragment  when size is not 'sm'
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [A11yProgressTracker](spark-a11yprogresstracker.md) | 58.6 |

## How it compares

```mermaid
quadrantChart
    title ProgressTracker.StepIndicator
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ProgressTracker.StepIndicator: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTracker.StepLabel: [0.82, 0.64]
    Table.BulkBarSelectedCount: [0.34, 0.60]
    NavigationBarItemLayout: [0.13, 0.31]
    Badge: [0.12, 0.71]
    FocusGuard: [0.10, 0.48]
    Indent: [0.10, 0.24]
    IconWrapper: [0.08, 0.59]
    AnimatedHero: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [ProgressTracker.StepLabel](spark-ui-components-progresstracker-steplabel.md) |
| 0.23 | 1 | [Table.BulkBarSelectedCount](spark-ui-components-table-bulkbarselectedcount.md) |
| 0.26 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.26 | 1 | [Badge](../acme-design-system/fixture-feature-react-wrapper-badge.md) |
| 0.26 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.26 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.27 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.27 | 1 | [AnimatedHero](spark-animatedhero.md) |
| 0.27 | 8 | [EmphasizeDim1](../leboncoin-spark-android/spark-core-emphasizedim1.md), [EmphasizeDim2](../leboncoin-spark-android/spark-core-emphasizedim2.md), [EmphasizeDim3](../leboncoin-spark-android/spark-core-emphasizedim3.md), [EmphasizeDim4](../leboncoin-spark-android/spark-core-emphasizedim4.md), [EmphasizeDim5](../leboncoin-spark-android/spark-core-emphasizedim5.md), [EmphasizeDisable](../leboncoin-spark-android/spark-core-emphasizedisable.md) and 2 more |
| 0.27 | 1 | [Logo](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-logo-logo.md) |
| 0.27 | 1 | [FocusScope](../adobe-react-spectrum/react-aria-focus-focusscope.md) |
| 0.27 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.27 | 1 | [SparkTenantTheme](../leboncoin-spark-android/spark-catalog-sparktenanttheme.md) |
| 0.27 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.27 | 2 | [RatingDisplay.Count](spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](spark-ui-components-ratingdisplay-value.md) |
| 0.27 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |
| 0.27 | 1 | [DisabledContextProvider](../ant-design-ant-design/antd-disabledcontextprovider.md) |
| 0.27 | 2 | [DirectionProvider](../radix-ui-primitives/radix-ui-react-direction-directionprovider.md), [FocusScopeBranchProvider](../radix-ui-primitives/radix-ui-react-focus-scope-focusscopebranchprovider.md) |
| 0.27 | 1 | [PortalConsumer](../huntabyte-bits-ui/bits-ui-portalconsumer.md) |
| 0.27 | 1 | [Menu.SubMenu](../ant-design-ant-design/antd-menu-submenu.md) |
| 0.28 | 2 | [AnimatedButtons](spark-animatedbuttons.md), [Carousel.Viewport](spark-ui-components-carousel-viewport.md) |
| 0.28 | 1 | [CommandWrapper](../huntabyte-bits-ui/docs-commandwrapper.md) |
| 0.28 | 1 | [FloatingLayer](../huntabyte-bits-ui/bits-ui-floatinglayer.md) |
| 0.28 | 1 | [Menu.Item](../ant-design-ant-design/antd-menu-item.md) |
| 0.28 | 1 | [Avatar.Placeholder](spark-ui-components-avatar-placeholder.md) |
| 0.28 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.28 | 1 | [Skeleton.Node](../ant-design-ant-design/antd-skeleton-node.md) |
| 0.28 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 8. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/progress-tracker/ProgressTrackerStepIndicator.tsx`
- Read on 2026-12-02
- Fingerprint `dfdb42c6428a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
