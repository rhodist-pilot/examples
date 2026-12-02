---
component: NG-ZORRO/ng-zorro-antd#components/splitter/splitter-panel.component.ts:NzSplitterPanel
name: NzSplitterPanel
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@laffery"
ownerSource: codeowners
version: 22.2.1
score: 72.9
dimensions:
  accessibility: null
  api-design: 0.8667
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8754
  resilience: 0.3333
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/descriptions/descriptions-item.component.ts:NzDescriptionsItem
  - NG-ZORRO/ng-zorro-antd#components/select/option-group.component.ts:NzOptionGroup
  - NG-ZORRO/ng-zorro-antd#components/card/card-tab.component.ts:NzCardTab
  - NG-ZORRO/ng-zorro-antd#components/image/image-group.component.ts:NzImageGroup
  - NG-ZORRO/ng-zorro-antd#components/table/src/table/title-footer.component.ts:NzTableTitleFooter
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: "032638519497"
---

# NzSplitterPanel

[← all components](../../README.md) · 72.9 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@laffery](https://github.com/laffery) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSplitterPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzSplitterPanel"]{1.000, 0.867, 0.000, 0.400, 0.875, 1.000, 1.000, 0.333, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 87% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 33%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzDefaultSize, nzMin, nzMax, nzSize, nzCollapsible, nzResizable. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 4 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
ng-content  slot: default  ·  conditionally
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSplitterPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSplitterPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    NzDescriptionsItem: [0.82, 0.58]
    NzOptionGroup: [0.75, 0.64]
    NzCardTab: [0.33, 0.60]
    NzImageGroup: [0.25, 0.63]
    NzTableTitleFooter: [0.14, 0.60]
    NzOptionItemGroup: [0.11, 0.62]
    ScrollArea: [0.11, 0.10]
    MenubarMenu: [0.08, 0.19]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [NzDescriptionsItem](ng-zorro-antd-nzdescriptionsitem.md) |
| 0.09 | 1 | [NzOptionGroup](ng-zorro-antd-nzoptiongroup.md) |
| 0.16 | 1 | [NzCardTab](ng-zorro-antd-nzcardtab.md) |
| 0.17 | 1 | [NzImageGroup](ng-zorro-antd-nzimagegroup.md) |
| 0.19 | 1 | [NzTableTitleFooter](ng-zorro-antd-nztabletitlefooter.md) |
| 0.19 | 1 | [NzOptionItemGroup](ng-zorro-antd-nzoptionitemgroup.md) |
| 0.19 | 1 | [ScrollArea](../huntabyte-bits-ui/docs-scrollarea.md) |
| 0.20 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |
| 0.20 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-vue-forceportalroot.md) |
| 0.20 | 1 | [NzListItemAction](ng-zorro-antd-nzlistitemaction.md) |
| 0.20 | 1 | [Portal · bits-ui](../huntabyte-bits-ui/bits-ui-portal.md) |
| 0.20 | 2 | [NzTabAddButton](ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](ng-zorro-antd-nztabclosebutton.md) |
| 0.20 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.20 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.20 | 1 | [IconContext](../haruaki07-phosphor-svelte/i/phosphor-svelte-iconcontext.md) |
| 0.20 | 1 | [PortalGroup](../tailwindlabs-headlessui/headlessui-vue-portalgroup.md) |
| 0.20 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.20 | 1 | [Label](../tailwindlabs-headlessui/headlessui-vue-label.md) |
| 0.20 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.20 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.20 | 6 | [CheckboxInput](../huntabyte-bits-ui/bits-ui-checkboxinput.md), [DateFieldHiddenInput](../huntabyte-bits-ui/bits-ui-datefieldhiddeninput.md), [RadioGroupInput](../huntabyte-bits-ui/bits-ui-radiogroupinput.md), [RatingGroupInput](../huntabyte-bits-ui/bits-ui-ratinggroupinput.md), [SwitchInput](../huntabyte-bits-ui/bits-ui-switchinput.md), [TimeFieldHiddenInput](../huntabyte-bits-ui/bits-ui-timefieldhiddeninput.md) |
| 0.20 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.21 | 2 | [Portal · @headlessui/vue](../tailwindlabs-headlessui/headlessui-vue-portal.md), [TabPanels](../tailwindlabs-headlessui/headlessui-vue-tabpanels.md) |
| 0.21 | 1 | [SparkUIProgressBarIndeterminate](../leboncoin-spark-ios/spark-sparkuiprogressbarindeterminate.md) |
| 0.21 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.21 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-vue-disclosurepanel.md) |
| 0.21 | 1 | [NModalProvider](../tusen-ai-naive-ui/naive-ui-nmodalprovider.md) |
| 0.21 | 3 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/splitter/splitter-panel.component.ts`
- Read on 2026-12-02
- Fingerprint `032638519497`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
