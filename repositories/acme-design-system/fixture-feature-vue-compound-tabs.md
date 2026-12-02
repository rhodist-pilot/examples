---
component: acme/design-system#feature-vue-compound/src/Tabs/Tabs.ts:Tabs
name: Tabs
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.1.0
score: 88.96
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.4286
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 5
failing:
  - component-description
  - edge-case-coverage
  - state-coverage
  - usage-examples
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/legacy-grid/src/Row.tsx:Row
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-title.component.ts:NzModalTitle
  - tusen-ai/naive-ui#src/dropdown/src/DropdownDivider.tsx:DropdownDivider
  - tusen-ai/naive-ui#src/typography/src/a.tsx:A
  - tusen-ai/naive-ui#src/input/src/InputGroup.tsx:InputGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 741ecc7ef4a7
---

# Tabs

[← all components](../../README.md) · 89.0 · vue · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tabs
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Tabs"]{1.000, 1.000, 0.429, 0.740, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 3 of 6 | 43%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Tabs
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tabs: [0.93, 0.50] radius: 8, color: #1a7f37
    Row: [0.82, 0.21]
    NzModalTitle: [0.68, 0.35]
    DropdownDivider: [0.34, 0.19]
    A +3 tied: [0.25, 0.21]
    InputGroupLabel: [0.22, 0.10]
    NIconWrapper: [0.12, 0.23]
    Wave: [0.09, 0.20]
    NzListItemMetaDescription: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.16 | 1 | [NzModalTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmodaltitle.md) |
| 0.18 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.19 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.19 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.20 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.20 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.20 | 1 | [NzListItemMetaDescription](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.20 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.20 | 1 | [NzDropdownMenu](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdropdownmenu.md) |
| 0.21 | 1 | [NzTooltip](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztooltip.md) |
| 0.21 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.21 | 1 | [Step](../tusen-ai-naive-ui/naive-ui-step.md) |
| 0.21 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.21 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.21 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.21 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.21 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.22 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.22 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.22 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.22 | 1 | [FooterCol](../ng-zorro-ng-zorro-antd/ng-zorro-antd-footercol.md) |
| 0.22 | 2 | [Slider.MaxValue](../leboncoin-spark-web/spark-ui-components-slider-maxvalue.md), [Slider.MinValue](../leboncoin-spark-web/spark-ui-components-slider-minvalue.md) |
| 0.22 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.22 | 1 | [Card.Grid](../ant-design-ant-design/antd-card-grid.md) |
| 0.22 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.22 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.22 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.23 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.23 | 1 | [ToggleBar](../tusen-ai-naive-ui/naive-ui-togglebar.md) |
| 0.23 | 1 | [ColorPickerSwatches](../tusen-ai-naive-ui/naive-ui-colorpickerswatches.md) |
| 0.23 | 1 | [Space.Addon](../ant-design-ant-design/antd-space-addon.md) |
| 0.23 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.23 | 1 | [Space.Compact](../ant-design-ant-design/antd-space-compact.md) |
| 0.23 | 1 | [Frozen](../tailwindlabs-headlessui/headlessui-react-frozen.md) |
| 0.24 | 1 | [Carousel.PagePicker](../leboncoin-spark-web/spark-ui-components-carousel-pagepicker.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-vue-compound/src/Tabs/Tabs.ts`
- Read on 2026-12-02
- Fingerprint `741ecc7ef4a7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
