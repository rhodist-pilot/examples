---
component: huntabyte/bits-ui#docs/src/lib/components/page-header/page-header-description.svelte:PageHeaderDescription
name: PageHeaderDescription
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 55.42
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 0.9167
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/ui/badge.svelte:Badge
  - huntabyte/bits-ui#docs/src/lib/components/markdown/blockquote.svelte:Blockquote
  - huntabyte/bits-ui#docs/src/lib/components/markdown/code.svelte:Code
  - huntabyte/bits-ui#docs/src/lib/components/markdown/p.svelte:P
  - huntabyte/bits-ui#docs/src/lib/components/markdown/pre.svelte:Pre
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: dbe7940119c6
---

# PageHeaderDescription

[← all components](../../README.md) · 55.4 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PageHeaderDescription
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["PageHeaderDescription"]{1.000, 0.200, 0.000, 0.000, 1.000, 0.917, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, children. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: class, children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 101232 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 48% | The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
p
└─ slot  slot: default
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [DocPageHeader](docs-docpageheader.md) | 61.6 |

## Measures the same as

Rhodist measured this component as identical to 5 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Badge](docs-docs-src-lib-components-ui-badge-badge.md) | identical |
| [Blockquote](docs-blockquote.md) | identical |
| [Code](docs-code.md) | identical |
| [P](docs-p.md) | identical |
| [Pre](docs-pre.md) | identical |

## How it compares

```mermaid
quadrantChart
    title PageHeaderDescription
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PageHeaderDescription +5 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    P · naive-ui: [0.82, 0.52]
    Blockquote · naive-ui: [0.66, 0.78]
    GradientText: [0.58, 0.55]
    CommandLabel: [0.45, 0.61]
    WordCount: [0.20, 0.76]
    Callout: [0.18, 0.49]
    NzSkeletonElementInput: [0.12, 0.90]
    NzHighlight: [0.08, 0.65]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 5 | [Badge](docs-docs-src-lib-components-ui-badge-badge.md), [Blockquote · docs](docs-blockquote.md), [Code](docs-code.md), [P · docs](docs-p.md), [Pre](docs-pre.md) |
| 0.12 | 1 | [P · naive-ui](../tusen-ai-naive-ui/naive-ui-p.md) |
| 0.13 | 1 | [Blockquote · naive-ui](../tusen-ai-naive-ui/naive-ui-blockquote.md) |
| 0.13 | 1 | [GradientText](../tusen-ai-naive-ui/naive-ui-gradienttext.md) |
| 0.14 | 1 | [CommandLabel](bits-ui-commandlabel.md) |
| 0.15 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.15 | 1 | [Callout](docs-callout.md) |
| 0.16 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.16 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.16 | 1 | [LogLine](../tusen-ai-naive-ui/naive-ui-logline.md) |
| 0.17 | 2 | [RatingDisplay.Count](../leboncoin-spark-web/spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](../leboncoin-spark-web/spark-ui-components-ratingdisplay-value.md) |
| 0.17 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.18 | 1 | [NzSkeletonElementImage](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementimage.md) |
| 0.18 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.19 | 1 | [VisuallyHidden · bits-ui](bits-ui-visuallyhidden.md) |
| 0.19 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden · @radix-ui/react-visually-hidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.19 | 1 | [A11YLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.19 | 1 | [ComboboxInternalDismissButton](../mui-base-ui/base-ui-react-comboboxinternaldismissbutton.md) |
| 0.19 | 1 | [NzBreadCrumbItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.20 | 1 | [ScrollArea](docs-scrollarea.md) |
| 0.20 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |
| 0.21 | 1 | [FocusGuard](../mui-base-ui/base-ui-react-focusguard.md) |
| 0.21 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.21 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.21 | 1 | [ProgressTracker.StepLabel](../leboncoin-spark-web/spark-ui-components-progresstracker-steplabel.md) |
| 0.21 | 1 | [PopoverContent](docs-popovercontent.md) |
| 0.21 | 2 | [PropsBindableBadge](docs-propsbindablebadge.md), [PropsRequiredBadge](docs-propsrequiredbadge.md) |
| 0.21 | 1 | [TableCaption](docs-tablecaption.md) |
| 0.22 | 1 | [Table.BulkBarSelectedCount](../leboncoin-spark-web/spark-ui-components-table-bulkbarselectedcount.md) |
| 0.22 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.22 | 1 | [MenubarMenu](bits-ui-menubarmenu.md) |
| 0.22 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/page-header/page-header-description.svelte`
- Read on 2026-12-02
- Fingerprint `dbe7940119c6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
