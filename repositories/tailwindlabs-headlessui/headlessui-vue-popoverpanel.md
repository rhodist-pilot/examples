---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverPanel
name: PopoverPanel
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 77.63
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.5947
  composition: 0.25
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 1
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - few-todos
  - input-documentation
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverButton
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverGroup
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverOverlay
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogPanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 89c4e3b9d7fc
---

# PopoverPanel

[← all components](../../README.md) · 77.6 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title PopoverPanel
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["PopoverPanel"]{1.000, 1.000, 0.071, 0.740, 1.000, 0.595, 1.000, 1.000, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 2 | 100% |
| Code Quality | 0.08 | 70% | 3 of 6 | 59%, below threshold |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 25%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, focus, id. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 33 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| File size | Code Quality | 37% | The component is small enough to read in one sitting. | The component is 679 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 48636 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component  onFocus
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **component** — Rhodist could not tell what kind of element \<component> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Popover](playground-vue-popover.md) | 60.6 |

## How it compares

```mermaid
quadrantChart
    title PopoverPanel
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    PopoverPanel: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverButton: [0.82, 0.50]
    PopoverGroup: [0.30, 0.50]
    PopoverOverlay: [0.27, 0.72]
    TabPanel: [0.25, 0.86]
    DialogPanel: [0.15, 0.74]
    MenuButton: [0.11, 0.90]
    DialogBackdrop: [0.09, 0.79]
    DialogOverlay: [0.08, 0.86]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.19 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.19 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.20 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.21 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.22 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.23 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.23 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.23 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.23 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.24 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.24 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.24 | 2 | [RadioLabel](../leboncoin-spark-web/spark-ui-components-radiolabel.md), [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) |
| 0.25 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.25 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.25 | 1 | [DisclosurePanel](headlessui-vue-disclosurepanel.md) |
| 0.25 | 1 | [Popover](../tusen-ai-naive-ui/naive-ui-popover.md) |
| 0.25 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.26 | 1 | [Dropdown](../tusen-ai-naive-ui/naive-ui-dropdown.md) |
| 0.26 | 1 | [Label](headlessui-vue-label.md) |
| 0.26 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.26 | 1 | [NIcon](../tusen-ai-naive-ui/naive-ui-nicon.md) |
| 0.26 | 2 | [Collapsible.Content](../leboncoin-spark-web/spark-ui-components-collapsible-content.md), [Collapsible.Trigger](../leboncoin-spark-web/spark-ui-components-collapsible-trigger.md) |
| 0.26 | 1 | [NzTableTitleFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabletitlefooter.md) |
| 0.26 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.26 | 1 | [Popselect](../tusen-ai-naive-ui/naive-ui-popselect.md) |
| 0.26 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.26 | 1 | [LinkBox.Link](../leboncoin-spark-web/spark-ui-components-linkbox-link.md) |
| 0.26 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.27 | 1 | [NzOptionItemGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptionitemgroup.md) |
| 0.27 | 2 | [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md), [SubMenu](../react-component-menu/rc-component-menu-submenu.md) |
| 0.27 | 1 | [ForcePortalRoot](headlessui-vue-forceportalroot.md) |
| 0.27 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.27 | 1 | [SwitcherIconCom](../ant-design-ant-design/antd-switchericoncom.md) |
| 0.27 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/popover/popover.ts`
- Read on 2026-12-02
- Fingerprint `89c4e3b9d7fc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
