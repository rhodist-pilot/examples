---
component: acme/design-system#feature-vue-indirection/src/Chip/Chip.ts:ChipGroup
name: ChipGroup
repository: acme/design-system
origin: written
owner: null
ownerSource: null
version: 1.2.0
score: 83.53
dimensions:
  accessibility: 0.75
  api-design: 0.8
  code-quality: 1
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
findings: 7
failing:
  - accessibility-tests
  - component-description
  - edge-case-coverage
  - semantic-elements
  - typed-inputs
  - usage-examples
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/button-group/src/ButtonGroup.tsx:ButtonGroup
  - tusen-ai/naive-ui#src/float-button-group/src/FloatButtonGroup.tsx:FloatButtonGroup
  - shoelace-style/webawesome#packages/webawesome/src/components/carousel-item/carousel-item.ts:WaCarouselItem
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuGroup
  - tusen-ai/naive-ui#src/avatar-group/src/AvatarGroup.tsx:AvatarGroup
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 042b22ade072
---

# ChipGroup

[← all components](../../README.md) · 83.5 · vue · acme/design-system

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ChipGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ChipGroup"]{0.750, 1.000, 0.800, 0.688, 0.400, 1.000, 1.000, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 4 · 1 could not be checked | 75%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 5 of 7 | 69%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 2 could not be checked | 100% |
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
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Usage examples | Documentation | 33% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 1 of 3 found. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: tone. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div  role="group"  ·  aria-label="(dynamic)"
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ChipGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ChipGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ButtonGroup: [0.82, 0.19]
    FloatButtonGroup: [0.69, 0.13]
    WaCarouselItem: [0.45, 0.32]
    MenuGroup: [0.29, 0.13]
    AvatarGroup: [0.11, 0.20]
    NMenuOptionGroup: [0.10, 0.10]
    NzCardTab: [0.09, 0.37]
    BadgeGroup: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [ButtonGroup](../tusen-ai-naive-ui/naive-ui-buttongroup.md) |
| 0.11 | 1 | [FloatButtonGroup](../tusen-ai-naive-ui/naive-ui-floatbuttongroup.md) |
| 0.15 | 1 | [WaCarouselItem](../shoelace-style-webawesome/awesome-me-webawesome-wacarouselitem.md) |
| 0.18 | 1 | [MenuGroup](../radix-ui-primitives/radix-ui-react-menu-menugroup.md) |
| 0.20 | 1 | [AvatarGroup](../tusen-ai-naive-ui/naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) |
| 0.21 | 1 | [NMenuOptionGroup](../tusen-ai-naive-ui/naive-ui-nmenuoptiongroup.md) |
| 0.21 | 1 | [NzCardTab](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcardtab.md) |
| 0.21 | 1 | [BadgeGroup](fixture-feature-react-wrapper-badgegroup.md) |
| 0.22 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.22 | 1 | [NzImageGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimagegroup.md) |
| 0.23 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.23 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.23 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.23 | 1 | [SparkUIProgressBar](../leboncoin-spark-ios/spark-sparkuiprogressbar.md) |
| 0.23 | 1 | [NDialogProvider](../tusen-ai-naive-ui/naive-ui-ndialogprovider.md) |
| 0.23 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.23 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.23 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.23 | 1 | [TabList](fixture-feature-vue-compound-tablist.md) |
| 0.23 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.23 | 1 | [NzOptionGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptiongroup.md) |
| 0.23 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.24 | 1 | [NzDescriptionsItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) |
| 0.24 | 1 | [RangeCalendarSpreadPropsTest](../sveltejs-kit/tests-rangecalendarspreadpropstest.md) |
| 0.24 | 1 | [NModalProvider](../tusen-ai-naive-ui/naive-ui-nmodalprovider.md) |
| 0.24 | 2 | [IconSwitchTransition](../tusen-ai-naive-ui/naive-ui-iconswitchtransition.md), [Wrapper](../tusen-ai-naive-ui/naive-ui-wrapper.md) |
| 0.24 | 5 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md), [NzContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcontent.md), [NzFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfooter.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `feature-vue-indirection/src/Chip/Chip.ts`
- Read on 2026-12-02
- Fingerprint `042b22ade072`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
