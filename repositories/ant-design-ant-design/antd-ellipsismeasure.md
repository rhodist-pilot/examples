---
component: ant-design/ant-design#components/typography/Base/Ellipsis.tsx:EllipsisMeasure
name: EllipsisMeasure
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 49.04
dimensions:
  accessibility: null
  api-design: 0.6667
  code-quality: 0.75
  composition: 0.625
  dependencies: 1
  documentation: 0.2063
  i18n: 0.8
  performance: 0.5
  resilience: 0.25
  security: 1
  testing: 0
  token-compliance: 0.24
  versioning: 1
findings: 18
failing:
  - changelog
  - color-tokens
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - pluralization
  - simple-functions
  - style-overrides
  - test-existence
  - theme-compatibility
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/card/Card.kt:CardHeading
  - acme/design-system#feature-react-composition/src/Field/Field.tsx:Field
  - timolins/react-hot-toast#src/components/toaster.tsx:Toaster
  - huntabyte/bits-ui#docs/src/lib/components/homepage/card-timer.svelte:CardTimer
  - huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/sub-item.svelte:SubItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 4621b8df902e
---

# EllipsisMeasure

[← all components](../../README.md) · 49.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title EllipsisMeasure
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["EllipsisMeasure"]{0.240, 0.667, 0.206, 0.000, 0.500, 0.750, 1.000, 0.800, 0.250, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 3 | 24%, below threshold |
| API Design | 0.10 | 70% | 3 of 6 | 67%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 75% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Color tokens | Design Token Compliance | 0% | Every color value that a design token could carry comes from one. | Replace hardcoded color values with references to the organization's design tokens. This is what makes theme switching possible. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Theme compatibility | Design Token Compliance | 0% | Every visual property changes with the active theme. | Drive visual properties through theme-contextual mechanisms (custom properties, theme objects, environment values) so they change with the active theme. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 22% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: enableMeasure, text, width, rows, children, onEllipsis, expanded. |
| Input naming | API Design | 67% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: text (slot). |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 13 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |

## What the linter found

13 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/typography/Base/Ellipsis.tsx:132` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'nodeList' |
| `components/typography/Base/Ellipsis.tsx:132` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: text |
| `components/typography/Base/Ellipsis.tsx:136` | `react/exhaustive-deps` | error | React Hook useMemo has a complex expression in the dependency array. |
| `components/typography/Base/Ellipsis.tsx:136` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'nodeList', and 'children' |
| `components/typography/Base/Ellipsis.tsx:136` | `react/exhaustive-deps` | error | React Hook useMemo has unnecessary dependency: text |
| `components/typography/Base/Ellipsis.tsx:136` | `react/use-memo` | error | Expected the dependency list for useMemo to be an array literal |
| `components/typography/Base/Ellipsis.tsx:158` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a missing dependency: 'nodeLen' |
| `components/typography/Base/Ellipsis.tsx:163` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a complex expression in the dependency array. |
| `components/typography/Base/Ellipsis.tsx:178` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'nodeLen', 'rows', and 'onEllipsis' |
| `components/typography/Base/Ellipsis.tsx:209` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a missing dependency: 'ellipsisHeight' |
| `components/typography/Base/Ellipsis.tsx:240` | `react/exhaustive-deps` | error | React Hook useMemo has missing dependencies: 'rows', 'enableMeasure', 'canEllipsis', and 'children' |
| `components/typography/Base/Ellipsis.tsx:249` | `react/exhaustive-deps` | error | React Hook useMemo has a complex expression in the dependency array. |
| `components/typography/Base/Ellipsis.tsx:249` | `react/use-memo` | error | Expected the dependency list for useMemo to be an array literal |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 3 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ Fragment        when needEllipsis is STATUS_MEASURE_START
│  ├─ MeasureText  text from prop
│  ├─ MeasureText  text from prop
│  └─ MeasureText  text from i18n
├─ MeasureText     text from i18n  ·  when needEllipsis is STATUS_MEASURE_NEED_ELLIPSIS and ellipsisCutIndex is true and ellipsisCutIndex[0] is not ellipsisCutIndex[1]
└─ span            when needEllipsis is STATUS_MEASURE_PREPARE
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MeasureText | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title EllipsisMeasure
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    EllipsisMeasure: [0.93, 0.50] radius: 8, color: #1a7f37
    CardHeading: [0.82, 0.70]
    Field: [0.81, 0.84]
    Toaster: [0.61, 0.69]
    CardTimer: [0.49, 0.52]
    SubItem: [0.24, 0.65]
    AccessibleIcon: [0.18, 0.90]
    ProgressTrackerIndicatorView: [0.18, 0.64]
    TabBackgroundLineDeprecated: [0.08, 0.83]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [CardHeading](../leboncoin-spark-android/spark-cardheading.md) |
| 0.39 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.39 | 1 | [Toaster](../timolins-react-hot-toast/react-hot-toast-toaster.md) |
| 0.40 | 1 | [CardTimer](../huntabyte-bits-ui/docs-cardtimer.md) |
| 0.40 | 1 | [SubItem](../huntabyte-bits-ui/docs-subitem.md) |
| 0.41 | 1 | [AccessibleIcon](../radix-ui-primitives/radix-ui-react-accessible-icon-accessibleicon.md) |
| 0.41 | 1 | [ProgressTrackerIndicatorView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackerindicatorview.md) |
| 0.41 | 1 | [TabBackgroundLineDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabbackgroundlinedeprecated.md) |
| 0.41 | 1 | [CardAir](../huntabyte-bits-ui/docs-cardair.md) |
| 0.41 | 1 | [Item · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-raycast-item-item.md) |
| 0.41 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.41 | 1 | [Item · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-vercel-item-item.md) |
| 0.41 | 1 | [BorderItemView](../leboncoin-spark-ios/sparkdemo-borderitemview.md) |
| 0.41 | 1 | [CalendarDemoPresets](../huntabyte-bits-ui/docs-calendardemopresets.md) |
| 0.41 | 1 | [LayoutSpacingItemView](../leboncoin-spark-ios/sparkdemo-layoutspacingitemview.md) |
| 0.42 | 1 | [DimItemView](../leboncoin-spark-ios/sparkdemo-dimitemview.md) |
| 0.42 | 1 | [NavigationBarItemLayout](../leboncoin-spark-android/spark-catalog-navigationbaritemlayout.md) |
| 0.42 | 1 | [Autofill](../leboncoin-spark-android/spark-core-autofill.md) |
| 0.42 | 1 | [Item · antd](antd-item.md) |
| 0.42 | 1 | [Filler](../react-component-virtual-list/rc-component-virtual-list-filler.md) |
| 0.42 | 1 | [Row](antd-components-descriptions-row-row.md) |
| 0.42 | 1 | [TypographyItemView](../leboncoin-spark-ios/sparkdemo-typographyitemview.md) |
| 0.42 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.42 | 1 | [SparkBadgedBox](../leboncoin-spark-android/spark-sparkbadgedbox.md) |
| 0.42 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.42 | 1 | [BadgedBoxIntentPreview](../leboncoin-spark-android/spark-badgedboxintentpreview.md) |
| 0.42 | 2 | [AnimatedButtons](../leboncoin-spark-web/spark-animatedbuttons.md), [Carousel.Viewport](../leboncoin-spark-web/spark-ui-components-carousel-viewport.md) |
| 0.42 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.42 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.42 | 1 | [PaginationProvider](../leboncoin-spark-web/spark-ui-components-paginationprovider.md) |
| 0.42 | 1 | [AvatarLetterState](../leboncoin-spark-android/spark-avatarletterstate.md) |
| 0.42 | 1 | [Skeleton.Node](antd-skeleton-node.md) |
| 0.42 | 1 | [ComponentDecisionTree](../leboncoin-spark-web/spark-componentdecisiontree.md) |
| 0.42 | 2 | [FileUpload.Context](../leboncoin-spark-web/spark-ui-components-fileupload-context.md), [FormField.Control](../leboncoin-spark-web/spark-ui-components-formfield-control.md) |
| 0.42 | 1 | [CardSound](../huntabyte-bits-ui/docs-cardsound.md) |
| 0.42 | 1 | [TabLayout](../leboncoin-spark-android/spark-tablayout.md) |
| 0.42 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.42 | 1 | [StarUIView](../leboncoin-spark-ios/spark-staruiview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/typography/Base/Ellipsis.tsx`
- Read on 2026-12-02
- Fingerprint `4621b8df902e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
