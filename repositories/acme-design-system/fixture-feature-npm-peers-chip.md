---
component: acme/design-system#feature-npm-peers/src/Chip/Chip.tsx:Chip
name: Chip
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 78.87
dimensions:
  accessibility: 1
  api-design: 0.75
  code-quality: 1
  composition: 1
  dependencies: 0.875
  documentation: 0.9375
  i18n: 0.5
  performance: 1
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 6
failing:
  - changelog
  - edge-case-coverage
  - element-access
  - input-defaults
  - peer-dependency-correctness
  - test-existence
similar:
  - acme/design-system#feature-unshipped-demo/src/Tag/Tag.tsx:Tag
  - acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:Chip
  - leboncoin/spark-web#packages/components/src/table/TableBulkBar.tsx:Table.BulkBarSelectedCount
  - ant-design/ant-design#components/button/IconWrapper.tsx:IconWrapper
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx:ProgressTracker.StepLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: dce9caaa35fe
---

# Chip

[← all components](../../README.md) · 78.9 · react · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Chip
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Chip"]{1.000, 1.000, 0.750, 0.938, 0.000, 1.000, 1.000, 0.875, 0.500, 0.500, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 6 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 75% |
| Documentation | 0.10 | 70% | 6 of 7 | 94% |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 5 of 5 | 100% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 2 could not be checked | 88% |
| Internationalization | 0.04 | 50% | 1 of 1 | 50% |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Peer dependencies | Dependencies | 50% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react-dom. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span            text from computed
├─ span         text from prop
│  └─ children  text from prop  ·  slot: default
└─ button       name "Remove"  ·  "×"  ·  when onDismiss is true  ·  onKeyDown  ·  aria-label="Remove"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **button** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Chip
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Chip · fixture/feature-npm-peers: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag: [0.82, 0.44]
    Chip · fixture/feature-vue-indirection: [0.50, 0.74]
    Table.BulkBarSelectedCount: [0.47, 0.54]
    IconWrapper: [0.31, 0.53]
    ProgressTracker.StepLabel: [0.27, 0.59]
    Badge · fixture/feature-react-wrapper: [0.14, 0.68]
    Banner · fixture/feature-markdown-outliers: [0.10, 0.62]
    Banner · vendor/ui-kit: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Tag](fixture-feature-unshipped-demo-tag.md) |
| 0.27 | 1 | [Chip · @fixture/feature-vue-indirection](fixture-feature-vue-indirection-chip.md) |
| 0.27 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.29 | 1 | [IconWrapper](../ant-design-ant-design/antd-iconwrapper.md) |
| 0.30 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.31 | 1 | [Badge · @fixture/feature-react-wrapper](fixture-feature-react-wrapper-badge.md) |
| 0.31 | 1 | [Banner · @fixture/feature-markdown-outliers](fixture-feature-markdown-outliers-banner.md) |
| 0.32 | 1 | [Banner · @vendor/ui-kit](../vendor-ui-kit/vendor-ui-kit-banner.md) |
| 0.33 | 1 | [ProgressTracker.StepIndicator](../leboncoin-spark-web/spark-ui-components-progresstracker-stepindicator.md) |
| 0.34 | 1 | [AnimatedHero](../leboncoin-spark-web/spark-animatedhero.md) |
| 0.34 | 1 | [Banner · @fixture/feature-rhodist-ignore](fixture-feature-rhodist-ignore-banner.md) |
| 0.34 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.34 | 6 | [Badge · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.35 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.35 | 1 | [DocPageHeader](../huntabyte-bits-ui/docs-docpageheader.md) |
| 0.35 | 1 | [Field](fixture-feature-react-composition-field.md) |
| 0.35 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.35 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.35 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.35 | 1 | [Combobox.ItemText](../leboncoin-spark-web/spark-ui-components-combobox-itemtext.md) |
| 0.36 | 1 | [FileUpload.Dropzone](../leboncoin-spark-web/spark-ui-components-fileupload-dropzone.md) |
| 0.36 | 1 | [LocaleProvider](../ant-design-ant-design/antd-localeprovider.md) |
| 0.36 | 1 | [Alert](fixture-feature-vue-jsx-alert.md) |
| 0.36 | 1 | [Home](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.36 | 1 | [PriceTag](../acme-storefront/fixture-installed-storefront-pricetag.md) |
| 0.36 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.36 | 1 | [AccordionDemoCustomItem](../huntabyte-bits-ui/docs-accordiondemocustomitem.md) |
| 0.36 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.36 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.36 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.36 | 1 | [Menu.Submenu](../leboncoin-spark-web/spark-ui-components-menu-submenu.md) |
| 0.36 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.36 | 1 | [SizeContextProvider](../ant-design-ant-design/antd-sizecontextprovider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-npm-peers/src/Chip/Chip.tsx`
- Read on 2026-12-02
- Fingerprint `dce9caaa35fe`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
