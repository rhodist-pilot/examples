---
component: NG-ZORRO/ng-zorro-antd#components/tree-view/tree-view.ts:NzTreeView
name: NzTreeView
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 75.38
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: null
  security: 1
  testing: 0.52
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - import-hygiene
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/collapsible/src/collapsible.tsx:Collapsible
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/menu/menu.tsx:Menu
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItem
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:Accordion
  - radix-ui/primitives#packages/react/tabs/src/tabs.tsx:Tabs
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 075d167d6997
---

# NzTreeView

[← all components](../../README.md) · 75.4 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTreeView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzTreeView"]{1.000, 1.000, 0.000, 0.520, 0.595, 0.917, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 52%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 59% | The component delivers 70.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-tree-view
└─ div
   └─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-tree-view** — Rhodist could not tell what kind of element \<nz-tree-view> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTreeView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTreeView: [0.93, 0.50] radius: 8, color: #1a7f37
    Collapsible: [0.82, 0.34]
    Menu · headlessui/react: [0.40, 0.49]
    RadioGroupItem: [0.33, 0.40]
    Accordion: [0.32, 0.17]
    Tabs: [0.29, 0.33]
    AlertDialog: [0.17, 0.28]
    Tooltip · headlessui/react: [0.09, 0.14]
    ContextMenu +2 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.12 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.13 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.13 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.13 | 1 | [Tabs](../radix-ui-primitives/radix-ui-react-tabs-tabs.md) |
| 0.15 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.16 | 1 | [Tooltip · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.16 | 3 | [ContextMenu](../radix-ui-primitives/radix-ui-react-context-menu-contextmenu.md), [DropdownMenu](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenu.md), [HoverCard](../radix-ui-primitives/radix-ui-react-hover-card-hovercard.md) |
| 0.17 | 3 | [ContextMenuSub](../radix-ui-primitives/radix-ui-react-context-menu-contextmenusub.md), [DropdownMenuSub](../radix-ui-primitives/radix-ui-react-dropdown-menu-dropdownmenusub.md), [MenubarSub](../radix-ui-primitives/radix-ui-react-menubar-menubarsub.md) |
| 0.17 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.17 | 1 | [Menu · @radix-ui/react-menu](../radix-ui-primitives/radix-ui-react-menu-menu.md) |
| 0.17 | 1 | [PasswordToggleField](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefield.md) |
| 0.17 | 1 | [MenuSub](../radix-ui-primitives/radix-ui-react-menu-menusub.md) |
| 0.17 | 1 | [Menubar](../radix-ui-primitives/radix-ui-react-menubar-menubar.md) |
| 0.18 | 1 | [Tooltip · @radix-ui/react-tooltip](../radix-ui-primitives/radix-ui-react-tooltip-tooltip.md) |
| 0.18 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.18 | 1 | [NzTreeVirtualScrollView](ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.18 | 1 | [Toolbar](../radix-ui-primitives/radix-ui-react-toolbar-toolbar.md) |
| 0.18 | 1 | [Dialog · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.18 | 1 | [Avatar](../radix-ui-primitives/radix-ui-react-avatar-avatar.md) |
| 0.18 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.19 | 1 | [Popover · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-popover.md) |
| 0.19 | 1 | [Pagination](../leboncoin-spark-web/spark-ui-components-pagination.md) |
| 0.19 | 1 | [ScrollArea](../radix-ui-primitives/radix-ui-react-scroll-area-scrollarea.md) |
| 0.19 | 1 | [Portal](../tailwindlabs-headlessui/headlessui-react-portal.md) |
| 0.20 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.20 | 1 | [Popover · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-packages-components-src-popover-popover-popover.md) |
| 0.20 | 1 | [Popover · @radix-ui/react-popover](../radix-ui-primitives/radix-ui-react-popover-popover.md) |
| 0.20 | 1 | [Dialog · @radix-ui/react-dialog](../radix-ui-primitives/radix-ui-react-dialog-dialog.md) |
| 0.20 | 1 | [Upload.Dragger](../ant-design-ant-design/antd-upload-dragger.md) |
| 0.20 | 3 | [Checkbox](../radix-ui-primitives/radix-ui-react-checkbox-checkbox.md), [Radio](../radix-ui-primitives/radix-ui-react-radio-group-radio.md), [Switch](../radix-ui-primitives/radix-ui-react-switch-switch.md) |
| 0.21 | 2 | [HoverCardContent](../radix-ui-primitives/radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](../radix-ui-primitives/radix-ui-react-menu-menuradiogroup.md) |
| 0.21 | 1 | [Fieldset](../tailwindlabs-headlessui/headlessui-react-fieldset.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tree-view/tree-view.ts`
- Read on 2026-12-02
- Fingerprint `075d167d6997`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
