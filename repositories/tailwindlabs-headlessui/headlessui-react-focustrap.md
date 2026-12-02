---
component: tailwindlabs/headlessui#packages/@headlessui-react/src/components/focus-trap/focus-trap.tsx:FocusTrap
name: FocusTrap
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 2.2.10
score: 75.47
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9056
  composition: 0.75
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8572
  resilience: 1
  security: 1
  testing: 0.74
  token-compliance: 1
  versioning: null
findings: 9
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - input-documentation
  - state-coverage
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/popover/popover.tsx:PopoverButton
  - tusen-ai/naive-ui#src/date-picker/src/DatePicker.tsx:DatePicker
  - tusen-ai/naive-ui#src/date-picker/src/panel/month.tsx:Month
  - tusen-ai/naive-ui#src/notification/src/NotificationContainer.tsx:NotificationContainer
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 53c24b1419e2
---

# FocusTrap

[← all components](../../README.md) · 75.5 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title FocusTrap
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["FocusTrap"]{1.000, 0.500, 0.071, 0.740, 0.857, 0.906, 1.000, 1.000, 0.750, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 3 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 74% |
| Performance | 0.05 | 60% | 2 of 2 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 91% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: initialFocus, initialFocusFallback, containers, features. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: initialFocus, initialFocusFallback, containers, features. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 12% | Raw bundle is 42401 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ Hidden  when tabLockEnabled is true  ·  onFocus
└─ Hidden  when tabLockEnabled is true  ·  onFocus
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Hidden](headlessui-vue-hidden.md) | `../../internal/hidden` | 70.2 |

## How it compares

```mermaid
quadrantChart
    title FocusTrap
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    FocusTrap: [0.93, 0.50] radius: 8, color: #1a7f37
    PopoverButton: [0.82, 0.42]
    DatePicker: [0.39, 0.25]
    Month: [0.29, 0.27]
    NotificationContainer: [0.18, 0.19]
    MenuLabel +1 tied: [0.18, 0.28]
    Monthrange: [0.13, 0.10]
    CascaderSubmenu: [0.09, 0.19]
    Message: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [PopoverButton](headlessui-react-popoverbutton.md) |
| 0.15 | 1 | [DatePicker](../tusen-ai-naive-ui/naive-ui-datepicker.md) |
| 0.17 | 1 | [Month](../tusen-ai-naive-ui/naive-ui-month.md) |
| 0.18 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.18 | 2 | [MenuLabel](../radix-ui-primitives/radix-ui-react-menu-menulabel.md), [ProgressIndicator](../radix-ui-primitives/radix-ui-react-progress-progressindicator.md) |
| 0.19 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.20 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.20 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.20 | 1 | [Datetime](../tusen-ai-naive-ui/naive-ui-datetime.md) |
| 0.20 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.20 | 1 | [Date](../tusen-ai-naive-ui/naive-ui-date.md) |
| 0.21 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.21 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.21 | 1 | [RadioGroupItemTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) |
| 0.21 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.21 | 1 | [InternalTable](../ant-design-ant-design/antd-internaltable.md) |
| 0.21 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.21 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.22 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.22 | 1 | [MenubarContent](../radix-ui-primitives/radix-ui-react-menubar-menubarcontent.md) |
| 0.22 | 1 | [Daterange](../tusen-ai-naive-ui/naive-ui-daterange.md) |
| 0.22 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.22 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.22 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.22 | 1 | [KeyCaster](playground-vue-keycaster.md) |
| 0.22 | 1 | [PopperContent](../radix-ui-primitives/radix-ui-react-popper-poppercontent.md) |
| 0.22 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.22 | 1 | [MenuSubContent](../radix-ui-primitives/radix-ui-react-menu-menusubcontent.md) |
| 0.22 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.22 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |
| 0.23 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.23 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.23 | 1 | [Overlay](../react-component-dropdown/rc-component-dropdown-overlay.md) |
| 0.23 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.23 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.23 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.23 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.23 | 1 | [ToggleButton](../tusen-ai-naive-ui/naive-ui-togglebutton.md) |
| 0.23 | 1 | [ExtraContent](../react-component-tabs/rc-component-tabs-extracontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-react/src/components/focus-trap/focus-trap.tsx`
- Read on 2026-12-02
- Fingerprint `53c24b1419e2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
