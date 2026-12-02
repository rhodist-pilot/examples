---
component: acme/design-system#feature-vue-jsx/src/Alert/Alert.tsx:AlertList
name: AlertList
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 2.1.0
score: 86.02
dimensions:
  accessibility: 1
  api-design: 0.8
  code-quality: 0.9684
  composition: 1
  dependencies: 1
  documentation: 0.6875
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - element-access
  - usage-examples
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/typography/src/blockquote.tsx:Blockquote
  - tusen-ai/naive-ui#src/typography/src/p.tsx:P
  - huntabyte/bits-ui#docs/src/lib/components/ui/badge.svelte:Badge
  - huntabyte/bits-ui#docs/src/lib/components/markdown/blockquote.svelte:Blockquote
  - huntabyte/bits-ui#docs/src/lib/components/markdown/code.svelte:Code
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b44b65a510b9
---

# AlertList

[← all components](../../README.md) · 86.0 · vue · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AlertList
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["AlertList"]{1.000, 1.000, 0.800, 0.688, 0.400, 1.000, 0.968, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 5 of 5 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 97% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `feature-vue-jsx/src/Alert/Alert.tsx:108` | `jsx-a11y/no-redundant-roles` | error | The `ul` element has an implicit role of `list`. Defining this explicitly is redundant and should be avoided. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

2 elements, nested 1 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
p   name "Loading"  ·  conditionally rendered  ·  aria-busy="true"
ul  role="list"  ·  aria-label="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title AlertList
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AlertList: [0.93, 0.50] radius: 8, color: #1a7f37
    Blockquote · naive-ui: [0.82, 0.33]
    P · naive-ui: [0.66, 0.17]
    Badge +5 tied: [0.53, 0.10]
    NzBreadCrumbItem: [0.43, 0.31]
    GradientText: [0.34, 0.19]
    LogLine: [0.26, 0.31]
    NzHighlight: [0.17, 0.23]
    WordCount: [0.08, 0.32]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.26 | 1 | [Blockquote · naive-ui](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.26 | 1 | [P · naive-ui](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.27 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.27 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.27 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.27 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.27 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.28 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.28 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.28 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.28 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.28 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.29 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.29 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.29 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.29 | 1 | [VisuallyHidden · bits-ui](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.29 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.29 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.30 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden · @radix-ui/react-visually-hidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.30 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.30 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.31 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.31 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.31 | 1 | [Progress](../ant-design-ant-design/antd-components-spin-indicator-progress-progress.md) |
| 0.31 | 2 | [Ol](../tusen-ai-naive-ui/naive-ui-ol.md), [Ul](../tusen-ai-naive-ui/naive-ui-ul.md) |
| 0.31 | 1 | [SlotMachine](../tusen-ai-naive-ui/naive-ui-slotmachine.md) |
| 0.31 | 1 | [ScrollAreaScrollbarVisible](../huntabyte-bits-ui/bits-ui-scrollareascrollbarvisible.md) |
| 0.31 | 1 | [PopperContent](../huntabyte-bits-ui/bits-ui-poppercontent.md) |
| 0.31 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.31 | 1 | [Breadcrumb](../tusen-ai-naive-ui/naive-ui-breadcrumb.md) |
| 0.31 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-vue-jsx/src/Alert/Alert.tsx`
- Read on 2026-12-02
- Fingerprint `b44b65a510b9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
