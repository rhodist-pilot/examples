---
component: NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/codebox/highlight.component.ts:NzHighlight
name: NzHighlight
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 0.0.0-NOT-USED
score: 63.08
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/log/src/LogLine.tsx:LogLine
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementInput
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementAvatar
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementButton
  - tusen-ai/naive-ui#src/typography/src/p.tsx:P
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 997c1dd8b25d
---

# NzHighlight

[← all components](../../README.md) · 63.1 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzHighlight
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["NzHighlight"]{1.000, 0.800, 0.071, 0.000, 1.000, 0.938, 1.000, 0.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzCode. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
pre
└─ code
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzHighlight
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzHighlight: [0.93, 0.50] radius: 8, color: #1a7f37
    LogLine: [0.82, 0.65]
    NzSkeletonElementInput: [0.50, 0.81]
    NzSkeletonElementAvatar +1 tied: [0.28, 0.81]
    P · naive-ui: [0.22, 0.40]
    NzSkeletonElementImage: [0.19, 0.78]
    Blockquote · naive-ui: [0.17, 0.68]
    A11YLabel: [0.09, 0.90]
    Label +1 tied: [0.08, 0.77]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.08 | 1 | [NzSkeletonElementInput](ng-zorro-antd-nzskeletonelementinput.md) |
| 0.10 | 2 | [NzSkeletonElementAvatar](ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.11 | 1 | [P · naive-ui](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.12 | 1 | [NzSkeletonElementImage](ng-zorro-antd-nzskeletonelementimage.md) |
| 0.12 | 1 | [Blockquote · naive-ui](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.13 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.13 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.14 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.14 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.14 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.15 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.15 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.16 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.16 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.18 | 1 | [SlotMachineNumber](../tusen-ai-naive-ui/naive-ui-slotmachinenumber.md) |
| 0.19 | 1 | [RadioGroup.Radio](../leboncoin-spark-web/spark-ui-components-radiogroup-radio.md) |
| 0.19 | 2 | [DialogDescription](../radix-ui-primitives/radix-ui-react-dialog-dialogdescription.md), [PopoverDescription](../radix-ui-primitives/radix-ui-react-popover-popoverdescription.md) |
| 0.19 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.19 | 2 | [SliderRange](../radix-ui-primitives/radix-ui-react-slider-sliderrange.md), [SliderTrack](../radix-ui-primitives/radix-ui-react-slider-slidertrack.md) |
| 0.19 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.20 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.20 | 1 | [FormFieldMessage](../leboncoin-spark-web/spark-ui-components-formfieldmessage.md) |
| 0.20 | 1 | [Checkbox](../leboncoin-spark-web/spark-ui-components-checkbox.md) |
| 0.20 | 1 | [UIControlStateLabel](../leboncoin-spark-ios/spark-uicontrolstatelabel.md) |
| 0.20 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.21 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.21 | 1 | [NzBreadCrumbItem](ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.21 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `scripts/site/doc/app/codebox/highlight.component.ts`
- Read on 2026-12-02
- Fingerprint `997c1dd8b25d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
