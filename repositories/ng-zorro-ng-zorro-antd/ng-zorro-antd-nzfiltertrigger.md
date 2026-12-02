---
component: NG-ZORRO/ng-zorro-antd#components/table/src/addon/filter-trigger.component.ts:NzFilterTrigger
name: NzFilterTrigger
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 63.67
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5145
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/gradient-text/src/GradientText.tsx:GradientText
  - tusen-ai/naive-ui#src/typography/src/p.tsx:P
  - tusen-ai/naive-ui#src/typography/src/blockquote.tsx:Blockquote
  - huntabyte/bits-ui#docs/src/lib/components/ui/badge.svelte:Badge
  - huntabyte/bits-ui#docs/src/lib/components/markdown/blockquote.svelte:Blockquote
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ebbee3970b89
---

# NzFilterTrigger

[← all components](../../README.md) · 63.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NzFilterTrigger
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzFilterTrigger"]{1.000, 0.800, 0.000, 0.000, 0.514, 0.938, 1.000, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 51%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzActive, nzDropdownMenu, nzVisible, nzBackdrop, onNzVisibleChange. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 127247 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Typed inputs | API Design | 40% | Every input declares its type. | Add types to every public input. Untyped: nzActive, nzVisible, nzBackdrop. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 58% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 18903 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
span
└─ ng-content  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzFilterTrigger
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzFilterTrigger: [0.93, 0.50] radius: 8, color: #1a7f37
    GradientText: [0.82, 0.39]
    P · naive-ui: [0.65, 0.35]
    Blockquote · naive-ui: [0.61, 0.73]
    Badge +5 tied: [0.40, 0.18]
    NzSkeletonElementAvatar +1 tied: [0.33, 0.90]
    NzSkeletonElementInput: [0.32, 0.90]
    WordCount: [0.12, 0.70]
    LogLine: [0.08, 0.69]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.24 | 1 | [P · naive-ui](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.24 | 1 | [Blockquote · naive-ui](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.25 | 6 | [Badge](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](../huntabyte-bits-ui/docs-blockquote.md), [Code](../huntabyte-bits-ui/docs-code.md), [P · docs](../huntabyte-bits-ui/docs-p.md), [PageHeaderDescription](../huntabyte-bits-ui/docs-pageheaderdescription.md), [Pre](../huntabyte-bits-ui/docs-pre.md) |
| 0.25 | 2 | [NzSkeletonElementAvatar](ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.25 | 1 | [NzSkeletonElementInput](ng-zorro-antd-nzskeletonelementinput.md) |
| 0.26 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.26 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.26 | 1 | [NzHighlight](ng-zorro-antd-nzhighlight.md) |
| 0.27 | 1 | [CommandLabel](../huntabyte-bits-ui/bits-ui-commandlabel.md) |
| 0.27 | 1 | [NzListItemAction](ng-zorro-antd-nzlistitemaction.md) |
| 0.27 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.28 | 1 | [NzSkeletonElementImage](ng-zorro-antd-nzskeletonelementimage.md) |
| 0.28 | 2 | [DialogDescription](../radix-ui-primitives/radix-ui-react-dialog-dialogdescription.md), [PopoverDescription](../radix-ui-primitives/radix-ui-react-popover-popoverdescription.md) |
| 0.28 | 1 | [NzBreadCrumbItem](ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.28 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden · @radix-ui/react-visually-hidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.28 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.28 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.29 | 1 | [Callout](../huntabyte-bits-ui/docs-callout.md) |
| 0.29 | 1 | [NzThead](ng-zorro-antd-nzthead.md) |
| 0.29 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.29 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.29 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.29 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.29 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.30 | 1 | [NzCardTab](ng-zorro-antd-nzcardtab.md) |
| 0.30 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.30 | 1 | [VisuallyHidden · bits-ui](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.30 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.30 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.30 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/table/src/addon/filter-trigger.component.ts`
- Read on 2026-12-02
- Fingerprint `ebbee3970b89`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
