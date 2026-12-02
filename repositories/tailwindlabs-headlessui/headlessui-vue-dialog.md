---
component: tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:Dialog
name: Dialog
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 1.7.22
score: 73.12
dimensions:
  accessibility: 0.5
  api-design: 0.8125
  code-quality: 0.8226
  composition: 0.625
  dependencies: 1
  documentation: 0.0714
  i18n: null
  performance: 0.8712
  resilience: 1
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - input-documentation
  - semantic-elements
  - simple-functions
  - small-bundle
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:Popover
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabPanel
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/dialog/dialog.ts:DialogBackdrop
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/popover/popover.ts:PopoverOverlay
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b8f30af242aa
---

# Dialog

[← all components](../../README.md) · 73.1 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Dialog"]{0.500, 1.000, 0.813, 0.071, 0.800, 0.871, 0.823, 1.000, 1.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 6 of 7 | 81% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 4 of 5 | 87% |
| Code Quality | 0.08 | 70% | 7 of 8 | 82% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: as, static, unmount, open, initialFocus, id, role, onClose. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 47 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow. |
| Bundle size | Performance | 44% | The component's built code stays within the organization's budget for its category. | Raw bundle is 65003 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
component           role="(dynamic)"  ·  aria-modal="(dynamic)"  ·  aria-labelledby="(dynamic)"  ·  aria-describedby="(dynamic)"
└─ ForcePortalRoot
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **component** — Rhodist could not tell what kind of element \<component> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ForcePortalRoot](headlessui-vue-forceportalroot.md) | `../../internal/portal-force-root` | 70.3 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Dialog](playground-vue-dialog.md) | 52.8 |
| [TabsInDialog](playground-vue-tabsindialog.md) | 62.7 |
| [SlideOver](playground-vue-slideover.md) | 67.4 |

## How it compares

```mermaid
quadrantChart
    title Dialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dialog · headlessui/vue: [0.93, 0.50] radius: 8, color: #1a7f37
    Popover: [0.82, 0.56]
    PopoverPanel: [0.53, 0.66]
    TabPanel: [0.51, 0.90]
    DialogBackdrop: [0.47, 0.81]
    PopoverOverlay: [0.41, 0.80]
    DialogOverlay: [0.30, 0.86]
    PopoverButton: [0.21, 0.66]
    Listbox: [0.08, 0.67]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [Popover](headlessui-vue-popover.md) |
| 0.33 | 1 | [PopoverPanel](headlessui-vue-popoverpanel.md) |
| 0.33 | 1 | [TabPanel](headlessui-vue-tabpanel.md) |
| 0.34 | 1 | [DialogBackdrop](headlessui-vue-dialogbackdrop.md) |
| 0.34 | 1 | [PopoverOverlay](headlessui-vue-popoveroverlay.md) |
| 0.34 | 1 | [DialogOverlay](headlessui-vue-dialogoverlay.md) |
| 0.34 | 1 | [PopoverButton](headlessui-vue-popoverbutton.md) |
| 0.34 | 1 | [Listbox](headlessui-vue-listbox.md) |
| 0.35 | 1 | [PopoverGroup](headlessui-vue-popovergroup.md) |
| 0.35 | 1 | [DialogPanel](headlessui-vue-dialogpanel.md) |
| 0.35 | 1 | [Combobox](headlessui-vue-combobox.md) |
| 0.35 | 2 | [ComboboxLabel](headlessui-vue-comboboxlabel.md), [ListboxLabel](headlessui-vue-listboxlabel.md) |
| 0.35 | 1 | [ConfirmCancelBtn](../ant-design-ant-design/antd-confirmcancelbtn.md) |
| 0.35 | 1 | [Hidden](headlessui-vue-hidden.md) |
| 0.35 | 1 | [MenuButton](headlessui-vue-menubutton.md) |
| 0.36 | 1 | [TabGroup](headlessui-vue-tabgroup.md) |
| 0.36 | 1 | [Root](../leboncoin-spark-web/spark-ui-components-root.md) |
| 0.36 | 1 | [ConfirmOkBtn](../ant-design-ant-design/antd-confirmokbtn.md) |
| 0.36 | 1 | [NzCollapse](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapse.md) |
| 0.36 | 1 | [LinkBox](../leboncoin-spark-web/spark-ui-components-linkbox.md) |
| 0.37 | 1 | [Disclosure](headlessui-vue-disclosure.md) |
| 0.37 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.37 | 1 | [Dialog · @headlessui/react](headlessui-react-dialog.md) |
| 0.37 | 1 | [NzSubmenuInlineChild](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenuinlinechild.md) |
| 0.37 | 1 | [NzGraphEdge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphedge.md) |
| 0.37 | 1 | [NzOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoption.md) |
| 0.37 | 1 | [NzSpaceCompact](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspacecompact.md) |
| 0.37 | 1 | [NIcon](../tusen-ai-naive-ui/naive-ui-nicon.md) |
| 0.37 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.37 | 1 | [Form](../ant-design-compatible/ant-design-compatible-form.md) |
| 0.37 | 1 | [ConfigProvider](../ant-design-ant-design/antd-configprovider.md) |
| 0.37 | 1 | [Menu](headlessui-vue-menu.md) |
| 0.38 | 1 | [NzLayout](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlayout.md) |
| 0.38 | 1 | [TextareaGroup](../leboncoin-spark-web/spark-ui-components-textareagroup.md) |
| 0.38 | 1 | [ComboboxButton](headlessui-vue-comboboxbutton.md) |
| 0.38 | 1 | [DisclosureButton](headlessui-vue-disclosurebutton.md) |
| 0.38 | 2 | [NzTabAddButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabaddbutton.md), [NzTabCloseButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabclosebutton.md) |
| 0.38 | 1 | [NzGraphNode](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphnode.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/@headlessui-vue/src/components/dialog/dialog.ts`
- Read on 2026-12-02
- Fingerprint `b8f30af242aa`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
