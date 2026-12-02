---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabPanels
name: TabPanels
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 79.5
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.8154
  composition: 1
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8966
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - input-documentation
  - simple-functions
  - small-bundle
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/portal/portal.ts:Portal
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/portal/portal.ts:PortalGroup
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/internal/portal-force-root.ts:ForcePortalRoot
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/description/description.ts:Description
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/label/label.ts:Label
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fe55f1de9461
---

# TabPanels

[← all components](../../README.md) · 79.5 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabPanels
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TabPanels"]{1.000, 0.800, 0.071, 0.740, 0.897, 0.815, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 4 of 5 | 90% |
| Code Quality | 0.08 | 70% | 7 of 8 | 82% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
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
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Bundle size | Performance | 55% | The component's built code stays within the organization's budget for its category. | Raw bundle is 29122 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TabsInDialog](playground-vue-tabsindialog.md) | 62.7 |
| [Tabs](playground-vue-tabs.md) | 65.4 |
| [SimpleTabs](playground-vue-simpletabs.md) | 66.3 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Portal](headlessui-vue-portal.md) | identical |

## How it compares

```mermaid
quadrantChart
    title TabPanels
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabPanels +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    PortalGroup: [0.82, 0.44]
    ForcePortalRoot: [0.71, 0.37]
    Description: [0.62, 0.55]
    Label: [0.52, 0.55]
    DialogTitle: [0.46, 0.48]
    DisclosurePanel: [0.34, 0.53]
    SwitchGroup: [0.31, 0.53]
    NModalProvider: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [Portal](headlessui-vue-portal.md) |
| 0.02 | 1 | [PortalGroup](headlessui-vue-portalgroup.md) |
| 0.04 | 1 | [ForcePortalRoot](headlessui-vue-forceportalroot.md) |
| 0.06 | 1 | [Description](headlessui-vue-description.md) |
| 0.08 | 1 | [Label](headlessui-vue-label.md) |
| 0.09 | 1 | [DialogTitle](headlessui-vue-dialogtitle.md) |
| 0.11 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.12 | 1 | [SwitchGroup](headlessui-vue-switchgroup.md) |
| 0.16 | 1 | [NModalProvider](../tusen-ai-naive-ui/naive-ui-nmodalprovider.md) |
| 0.16 | 2 | [IconSwitchTransition](../tusen-ai-naive-ui/naive-ui-iconswitchtransition.md), [Wrapper](../tusen-ai-naive-ui/naive-ui-wrapper.md) |
| 0.17 | 1 | [Menu](headlessui-vue-menu.md) |
| 0.17 | 1 | [NDialogProvider](../tusen-ai-naive-ui/naive-ui-ndialogprovider.md) |
| 0.19 | 1 | [NzOptionGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptiongroup.md) |
| 0.19 | 1 | [NzDescriptionsItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzdescriptionsitem.md) |
| 0.19 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.20 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.20 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |
| 0.20 | 1 | [DropdownGroupHeader](../tusen-ai-naive-ui/naive-ui-dropdowngroupheader.md) |
| 0.20 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.20 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.21 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.21 | 1 | [NzSplitterPanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterpanel.md) |
| 0.21 | 1 | [NInjectionExtractor](../tusen-ai-naive-ui/naive-ui-ninjectionextractor.md) |
| 0.21 | 1 | [MyCustomElement](playground-react-mycustomelement.md) |
| 0.21 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.21 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.21 | 3 | [ButtonUISpinner](../leboncoin-spark-ios/spark-buttonuispinner.md), [IconButtonUIView](../leboncoin-spark-ios/spark-iconbuttonuiview.md), [SegmentedGaugeSegmentMarkerUIView](../leboncoin-spark-ios/spark-segmentedgaugesegmentmarkeruiview.md) |
| 0.21 | 3 | [ScrollAreaScrollbarAuto](../huntabyte-bits-ui/bits-ui-scrollareascrollbarauto.md), [ScrollAreaScrollbarHover](../huntabyte-bits-ui/bits-ui-scrollareascrollbarhover.md), [ScrollAreaScrollbarScroll](../huntabyte-bits-ui/bits-ui-scrollareascrollbarscroll.md) |
| 0.22 | 2 | [ScrollAreaScrollbarX](../huntabyte-bits-ui/bits-ui-scrollareascrollbarx.md), [ScrollAreaScrollbarY](../huntabyte-bits-ui/bits-ui-scrollareascrollbary.md) |
| 0.22 | 2 | [MemoChildren](../react-component-dialog/rc-component-dialog-memochildren.md), [PopupContent](../react-component-trigger/rc-component-trigger-popupcontent.md) |
| 0.22 | 1 | [HOC](../storybookjs-storybook/storybook-addon-docs-hoc.md) |
| 0.22 | 1 | [MenubarMenu](../huntabyte-bits-ui/bits-ui-menubarmenu.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/tabs/tabs.ts`
- Read on 2026-12-02
- Fingerprint `fe55f1de9461`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
