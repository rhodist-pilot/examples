---
component: ant-design/ant-design#components/spin/Indicator/Progress.tsx:Progress
name: Progress
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 68.32
dimensions:
  accessibility: 0.8
  api-design: 0.75
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8128
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - semantic-elements
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - acme/storefront#installed-storefront/src/PriceTag/PriceTag.tsx:PriceTag
  - mui/base-ui#combobox/utils/ComboboxInternalDismissButton.mjs:ComboboxInternalDismissButton
  - sveltejs/kit#tests/src/tests/utilities/bits-config/direction-probe.svelte:DirectionProbe
  - react-component/tree#es/Indent.js:Indent
  - ant-design/ant-design#components/steps/ProgressIcon.tsx:ProgressIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5e5dceef20a0
---

# Progress

[← all components](../../README.md) · 68.3 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Progress
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Progress"]{0.800, 1.000, 0.750, 0.143, 0.000, 0.813, 1.000, 1.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 4 of 5 | 80% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 81% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, percent. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span
└─ svg              role="progressbar"  ·  aria-valuemin="0"  ·  aria-valuemax="100"  ·  aria-valuenow="(dynamic)"
   ├─ CustomCircle
   └─ CustomCircle
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CustomCircle | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Progress
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Progress · antd: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag: [0.82, 0.66]
    ComboboxInternalDismissButton: [0.39, 0.75]
    DirectionProbe: [0.39, 0.65]
    Indent: [0.36, 0.29]
    ProgressIcon: [0.26, 0.90]
    FocusGuard: [0.22, 0.75]
    NzSkeletonElementImage: [0.18, 0.81]
    UIControlStateLabel: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.24 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.24 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.25 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.25 | 1 | [ProgressIcon](antd-progressicon.md) |
| 0.25 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.25 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.26 | 1 | [UIControlStateLabel](../leboncoin-spark-ios/spark-uicontrolstatelabel.md) |
| 0.26 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.26 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.27 | 1 | [SingleNumber](antd-singlenumber.md) |
| 0.27 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.27 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.28 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.28 | 1 | [WaSpinner](../shoelace-style-webawesome/awesome-me-webawesome-waspinner.md) |
| 0.28 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.29 | 1 | [TextComposable · spark-catalog](../leboncoin-spark-android/spark-catalog-textcomposable.md) |
| 0.29 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.29 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.29 | 1 | [SlotMachineNumber](../tusen-ai-naive-ui/naive-ui-slotmachinenumber.md) |
| 0.29 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.29 | 1 | [ScrollAreaDemo](../huntabyte-bits-ui/docs-scrollareademo.md) |
| 0.29 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.29 | 1 | [Progress · @radix-ui/react-progress](../radix-ui-primitives/radix-ui-react-progress-progress.md) |
| 0.30 | 1 | [TextComposable · spark](../leboncoin-spark-android/spark-textcomposable.md) |
| 0.30 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.30 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.30 | 1 | [A11yRatingDisplay](../leboncoin-spark-web/spark-a11yratingdisplay.md) |
| 0.30 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.30 | 1 | [SlotMachine](../tusen-ai-naive-ui/naive-ui-slotmachine.md) |
| 0.30 | 1 | [StarView](../leboncoin-spark-ios/sparkcomponentrating-starview.md) |
| 0.30 | 1 | [P · naive-ui](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.30 | 1 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/spin/Indicator/Progress.tsx`
- Read on 2026-12-02
- Fingerprint `5e5dceef20a0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
