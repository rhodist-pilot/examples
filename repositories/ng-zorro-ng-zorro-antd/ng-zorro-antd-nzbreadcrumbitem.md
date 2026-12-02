---
component: NG-ZORRO/ng-zorro-antd#components/breadcrumb/breadcrumb-item.component.ts:NzBreadCrumbItem
name: NzBreadCrumbItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 69.69
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0.2857
  i18n: null
  performance: 0.337
  resilience: 0
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - null-tolerance
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/input/src/WordCount.tsx:WordCount
  - NG-ZORRO/ng-zorro-antd#components/skeleton/skeleton-element.component.ts:NzSkeletonElementImage
  - tusen-ai/naive-ui#src/typography/src/p.tsx:P
  - tusen-ai/naive-ui#src/typography/src/blockquote.tsx:Blockquote
  - tusen-ai/naive-ui#src/gradient-text/src/GradientText.tsx:GradientText
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 319293c86fc7
---

# NzBreadCrumbItem

[← all components](../../README.md) · 69.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzBreadCrumbItem
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzBreadCrumbItem"]{1.000, 0.800, 0.286, 0.400, 0.337, 0.938, 1.000, 0.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 29%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 34%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 126111 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 18732 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span                     when nzOverlay is true
└─ nz-icon
nz-breadcrumb-separator  when nzBreadCrumbComponent.nzSeparator is true
span                     conditionally
└─ ng-content            slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-breadcrumb-separator** — Rhodist could not tell what kind of element \<nz-breadcrumb-separator> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzBreadCrumbItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzBreadCrumbItem: [0.93, 0.50] radius: 8, color: #1a7f37
    WordCount: [0.82, 0.52]
    NzSkeletonElementImage: [0.41, 0.65]
    P · naive-ui: [0.35, 0.24]
    Blockquote · naive-ui: [0.29, 0.54]
    GradientText: [0.14, 0.27]
    Badge +5 tied: [0.13, 0.10]
    VisuallyHidden · bits-ui: [0.10, 0.22]
    NzSkeletonElementInput: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.17 | 1 | [NzSkeletonElementImage](ng-zorro-antd-nzskeletonelementimage.md) |
| 0.18 | 1 | [P · naive-ui](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.18 | 1 | [Blockquote · naive-ui](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.19 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.19 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.20 | 1 | [VisuallyHidden · bits-ui](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.20 | 1 | [NzSkeletonElementInput](ng-zorro-antd-nzskeletonelementinput.md) |
| 0.20 | 2 | [NzSkeletonElementAvatar](ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.21 | 1 | [NzHighlight](ng-zorro-antd-nzhighlight.md) |
| 0.21 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |
| 0.21 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.22 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.23 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.23 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden · @radix-ui/react-visually-hidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.23 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.23 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.23 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.24 | 6 | [AvatarFallback](../huntabyte-bits-ui/bits-ui-avatarfallback.md), [CheckboxGroupLabel](../huntabyte-bits-ui/bits-ui-checkboxgrouplabel.md), [DateRangeFieldLabel](../huntabyte-bits-ui/bits-ui-daterangefieldlabel.md), [SliderRange](../huntabyte-bits-ui/bits-ui-sliderrange.md), [SwitchThumb](../huntabyte-bits-ui/bits-ui-switchthumb.md), [TimeRangeFieldLabel](../huntabyte-bits-ui/bits-ui-timerangefieldlabel.md) |
| 0.24 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.24 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.24 | 1 | [UIControlStateLabel](../leboncoin-spark-ios/spark-uicontrolstatelabel.md) |
| 0.24 | 5 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/breadcrumb/breadcrumb-item.component.ts`
- Read on 2026-12-02
- Fingerprint `319293c86fc7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
