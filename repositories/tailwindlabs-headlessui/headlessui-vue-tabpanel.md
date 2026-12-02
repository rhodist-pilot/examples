---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabPanel
name: TabPanel
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 83.67
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.7788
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
findings: 9
failing:
  - component-description
  - edge-case-coverage
  - input-documentation
  - simple-functions
  - small-bundle
  - state-coverage
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverOverlay
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogOverlay
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/internal/hidden.ts:Hidden
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogPanel
  - tusen-ai/naive-ui#src/notification/src/NotificationProvider.tsx:NotificationProvider
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: eeb1e5e8a7dc
---

# TabPanel

[← all components](../../README.md) · 83.7 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TabPanel
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["TabPanel"]{1.000, 1.000, 1.000, 0.071, 0.740, 0.897, 0.779, 1.000, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 4 of 5 | 90% |
| Code Quality | 0.08 | 70% | 7 of 8 | 78% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, id, tabIndex. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Bundle size | Performance | 55% | The component's built code stays within the organization's budget for its category. | Raw bundle is 29122 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `packages/@headlessui-vue/src/components/tabs/tabs.ts:511` | `vue/no-side-effects-in-computed-properties` | error | Unexpected side effect in computed function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Hidden  conditionally rendered  ·  aria-hidden="true"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Hidden](headlessui-vue-hidden.md) | `../../internal/hidden` | 70.2 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [TabsInDialog](playground-vue-tabsindialog.md) | 62.7 |
| [Tabs](playground-vue-tabs.md) | 65.4 |
| [SimpleTabs](playground-vue-simpletabs.md) | 66.3 |

## How it compares

```mermaid
quadrantChart
    title TabPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TabPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverOverlay: [0.82, 0.45]
    DialogOverlay: [0.51, 0.48]
    Hidden: [0.50, 0.23]
    DialogPanel: [0.35, 0.43]
    NotificationProvider: [0.17, 0.10]
    ComboboxLabel +1 tied: [0.13, 0.42]
    DialogBackdrop: [0.10, 0.45]
    PopoverPanel: [0.08, 0.37]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.14 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.15 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.16 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.19 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.19 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.19 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.20 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.20 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.20 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.21 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.22 | 2 | [RadioLabel](../leboncoin-spark-web/spark-ui-components-radiolabel.md), [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) |
| 0.22 | 1 | [Avatar.Image](../leboncoin-spark-web/spark-ui-components-avatar-image.md) |
| 0.22 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.22 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.22 | 1 | [NzTableTitleFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabletitlefooter.md) |
| 0.22 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.22 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.22 | 1 | [Label](headlessui-vue-label.md) |
| 0.22 | 2 | [NzTabAddButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabclosebutton.md) |
| 0.23 | 1 | [NzOptionItemGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptionitemgroup.md) |
| 0.23 | 2 | [Collapsible.Content](../leboncoin-spark-web/spark-ui-components-collapsible-content.md), [Collapsible.Trigger](../leboncoin-spark-web/spark-ui-components-collapsible-trigger.md) |
| 0.23 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.23 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.23 | 1 | [LinkBox.Link](../leboncoin-spark-web/spark-ui-components-linkbox-link.md) |
| 0.23 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.24 | 1 | [ForcePortalRoot](headlessui-vue-forceportalroot.md) |
| 0.24 | 1 | [NzTreeDropIndicator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreedropindicator.md) |
| 0.24 | 1 | [NzSplitterPanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsplitterpanel.md) |
| 0.24 | 1 | [Skeleton.Rectangle](../leboncoin-spark-web/spark-ui-components-skeleton-rectangle.md) |
| 0.24 | 1 | [Description](headlessui-vue-description.md) |
| 0.24 | 1 | [Avatar.Action](../leboncoin-spark-web/spark-ui-components-avatar-action.md) |
| 0.24 | 1 | [Tag](../leboncoin-spark-web/spark-ui-components-tag.md) |
| 0.24 | 1 | [TransferList](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.24 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.24 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/tabs/tabs.ts`
- Read on 2026-12-02
- Fingerprint `eeb1e5e8a7dc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
