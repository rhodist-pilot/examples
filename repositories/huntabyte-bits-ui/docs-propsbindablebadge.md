---
component: huntabyte/bits-ui#docs/src/lib/components/api-ref/props/props-bindable-badge.svelte:PropsBindableBadge
name: PropsBindableBadge
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 50.55
dimensions:
  accessibility: null
  api-design: 0.2
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7421
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - import-hygiene
  - input-defaults
  - input-documentation
  - light-dependencies
  - null-tolerance
  - state-coverage
  - test-existence
  - translatable-text
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/api-ref/props/props-required-badge.svelte:PropsRequiredBadge
  - huntabyte/bits-ui#docs/src/lib/components/ui/popover/popover-content.svelte:PopoverContent
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-x.svelte:ScrollAreaScrollbarX
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/scroll-area/components/scroll-area-scrollbar-y.svelte:ScrollAreaScrollbarY
  - storybookjs/storybook#svelte/HOC.svelte:HOC
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a29a23e012e7
---

# PropsBindableBadge

[← all components](../../README.md) · 50.5 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PropsBindableBadge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["PropsBindableBadge"]{1.000, 0.200, 0.000, 0.000, 0.742, 0.938, 1.000, 0.000, 0.000, 0.750, 1.000}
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
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 74% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: class. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 48% | The component delivers little code from outside its own repository. | The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Badge  "$bindable"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Badge** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Badge | `#lib/components/ui/badge.svelte` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [PropsTypeContentMobile](docs-propstypecontentmobile.md) | 56.4 |
| [PropsTable](docs-propstable.md) | 61.0 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [PropsRequiredBadge](docs-propsrequiredbadge.md) | identical |

## How it compares

```mermaid
quadrantChart
    title PropsBindableBadge
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PropsBindableBadge +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverContent: [0.82, 0.54]
    ScrollAreaScrollbarX +1 tied: [0.45, 0.71]
    HOC: [0.44, 0.60]
    ScrollAreaScrollbarAuto +2 tied: [0.44, 0.71]
    CheckboxInput +5 tied: [0.44, 0.70]
    MenubarMenu: [0.42, 0.65]
    RangeCalendarSpreadPropsTest: [0.35, 0.90]
    AccordionTestIsolated: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [PropsRequiredBadge](docs-propsrequiredbadge.md) |
| 0.02 | 1 | [PopoverContent](docs-popovercontent.md) |
| 0.07 | 2 | [ScrollAreaScrollbarX](bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](bits-ui-scrollareascrollbary.md) |
| 0.07 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.07 | 3 | [ScrollAreaScrollbarAuto](bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](bits-ui-scrollareascrollbarscroll.md) |
| 0.07 | 6 | [CheckboxInput](bits-ui-checkboxinput.md), [DateFieldHiddenInput](bits-ui-datefieldhiddeninput.md), [RadioGroupInput](bits-ui-radiogroupinput.md), [RatingGroupInput](bits-ui-ratinggroupinput.md), [SwitchInput](bits-ui-switchinput.md), [TimeFieldHiddenInput](bits-ui-timefieldhiddeninput.md) |
| 0.07 | 1 | [MenubarMenu](bits-ui-menubarmenu.md) |
| 0.08 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.11 | 1 | [AccordionTestIsolated](../sveltejs-kit/tests-accordiontestisolated.md) |
| 0.12 | 1 | [Spacer](../leboncoin-spark-android/spark-core-spacer.md) |
| 0.12 | 1 | [ScrollAreaScrollbarVisible](bits-ui-scrollareascrollbarvisible.md) |
| 0.13 | 1 | [Img](docs-img.md) |
| 0.13 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.13 | 1 | [ButtonDemo](docs-buttondemo.md) |
| 0.13 | 1 | [PreviewSwitch](docs-previewswitch.md) |
| 0.13 | 1 | [PopperContent](bits-ui-poppercontent.md) |
| 0.13 | 3 | [AccordionDemoMultiple](docs-accordiondemomultiple.md), [AccordionDemoSingle](docs-accordiondemosingle.md), [SegmentedGaugeMarkedSegmentView](../leboncoin-spark-ios/sparkcomponentsegmentedgauge-segmentedgaugemarkedsegmentview.md) |
| 0.14 | 5 | [AlertDialog.Portal](../leboncoin-spark-web/spark-ui-components-alertdialog-portal.md), [Dialog.Portal](../leboncoin-spark-web/spark-ui-components-dialog-portal.md), [Drawer.Portal](../leboncoin-spark-web/spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-inputgroup-trailingicon.md) |
| 0.14 | 3 | [FileUploadPreviewPDFViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewpdfviewer.md), [FileUploadPreviewVideoViewer](../leboncoin-spark-ios/sparkcomponentfileupload-fileuploadpreviewvideoviewer.md), [NavigationTrackingSideEffect](../leboncoin-spark-android/spark-catalog-navigationtrackingsideeffect.md) |
| 0.14 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.14 | 1 | [Progress.Track](../leboncoin-spark-web/spark-ui-components-progress-track.md) |
| 0.14 | 3 | [MenuArrow](bits-ui-menuarrow.md), [PopoverArrow](bits-ui-popoverarrow.md), [TooltipArrow](bits-ui-tooltiparrow.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/api-ref/props/props-bindable-badge.svelte`
- Read on 2026-12-02
- Fingerprint `a29a23e012e7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
