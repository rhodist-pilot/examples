---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogBackdrop
name: DialogBackdrop
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 81.35
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.8226
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.6328
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - edge-case-coverage
  - input-documentation
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogOverlay
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/internal/hidden.ts:Hidden
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverGroup
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverOverlay
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 62c1f981fc1c
---

# DialogBackdrop

[← all components](../../README.md) · 81.3 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DialogBackdrop
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["DialogBackdrop"]{1.000, 1.000, 1.000, 0.071, 0.740, 0.633, 0.823, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 3 of 5 | 63% |
| Code Quality | 0.08 | 70% | 7 of 8 | 82% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, id. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 47 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 65003 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow. |
| Compressed bundle size | Performance | 56% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 9659 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component           aria-hidden="true"
└─ ForcePortalRoot
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **component** — Rhodist could not tell what kind of element \<component> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ForcePortalRoot](headlessui-vue-forceportalroot.md) | `../../internal/portal-force-root` | 70.3 |

## How it compares

```mermaid
quadrantChart
    title DialogBackdrop
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DialogBackdrop: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogOverlay: [0.82, 0.55]
    Hidden: [0.49, 0.10]
    PopoverGroup: [0.44, 0.35]
    DialogPanel: [0.29, 0.47]
    PopoverOverlay: [0.28, 0.49]
    ComboboxLabel +1 tied: [0.21, 0.44]
    PopoverButton: [0.11, 0.35]
    TabPanel: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.16 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.16 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.18 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.18 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.18 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.19 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.19 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.22 | 2 | [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md), [MenuFilterRadioGroup](../mui-base-ui/base-ui-react-menufilterradiogroup.md) |
| 0.23 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.23 | 1 | [Dropdown](../tusen-ai-naive-ui/naive-ui-dropdown.md) |
| 0.23 | 1 | [Avatar.Image](../leboncoin-spark-web/spark-ui-components-avatar-image.md) |
| 0.24 | 1 | [NIcon](../tusen-ai-naive-ui/naive-ui-nicon.md) |
| 0.24 | 2 | [NzTabAddButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabclosebutton.md) |
| 0.25 | 1 | [NzTableTitleFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabletitlefooter.md) |
| 0.25 | 1 | [NzOptionItemGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoptionitemgroup.md) |
| 0.25 | 1 | [FieldRoot](../mui-base-ui/base-ui-react-fieldroot.md) |
| 0.25 | 2 | [MenuItemGroup](../react-component-menu/rc-component-menu-menuitemgroup.md), [SubMenu](../react-component-menu/rc-component-menu-submenu.md) |
| 0.25 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.25 | 2 | [ComboboxItem](../mui-base-ui/base-ui-react-comboboxitem.md), [SelectContent](../react-component-select/rc-component-select-selectcontent.md) |
| 0.25 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.25 | 1 | [NPerformantEllipsis](../tusen-ai-naive-ui/naive-ui-nperformantellipsis.md) |
| 0.25 | 1 | [Ellipsis](../tusen-ai-naive-ui/naive-ui-ellipsis.md) |
| 0.25 | 12 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 6 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 12. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/dialog/dialog.ts`
- Read on 2026-12-02
- Fingerprint `62c1f981fc1c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
