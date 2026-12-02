---
component: NG-ZORRO/ng-zorro-antd#components/tree-view/tree.ts:NzTreeView
name: NzTreeView
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 73.63
dimensions:
  accessibility: null
  api-design: 0.7667
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0.0476
  i18n: null
  performance: 0.5952
  resilience: 0.8333
  security: 1
  testing: 0.52
  token-compliance: 1
  versioning: 1
findings: 12
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - import-hygiene
  - input-documentation
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - radix-ui/primitives#packages/react/radio-group/src/radio-group.tsx:RadioGroupItem
  - react-component/field-form#es/index.js:RefForm
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/tooltip/tooltip.tsx:TooltipPanel
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialog
  - radix-ui/primitives#packages/react/accordion/src/accordion.tsx:Accordion
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 5d729bd8908c
---

# NzTreeView

[← all components](../../README.md) · 73.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTreeView
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTreeView"]{1.000, 0.767, 0.048, 0.520, 0.595, 0.917, 1.000, 0.833, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 77% |
| Documentation | 0.10 | 70% | 0 of 6 | 5%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 52%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Input documentation | Documentation | 17% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzChildrenAccessor, nzDataSource, nzTrackBy, nzDirectoryTree, nzBlockNode. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 50% | Every input declares its type. | Add types to every public input. Untyped: nzDataSource, nzDirectoryTree, nzBlockNode. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 59% | The component delivers 70.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTreeView
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTreeView · ng-zorro-antd: [0.93, 0.50] radius: 8, color: #1a7f37
    RadioGroupItem: [0.82, 0.49]
    RefForm: [0.68, 0.41]
    TooltipPanel: [0.46, 0.10]
    AlertDialog: [0.45, 0.42]
    Accordion: [0.45, 0.35]
    Menu · headlessui/react: [0.33, 0.54]
    AcmeFormElement: [0.10, 0.60]
    Focusable: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [RadioGroupItem](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitem.md) |
| 0.24 | 1 | [RefForm](../react-component-field-form/rc-component-form-refform.md) |
| 0.25 | 1 | [TooltipPanel](../tailwindlabs-headlessui/headlessui-react-tooltippanel.md) |
| 0.25 | 1 | [AlertDialog](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialog.md) |
| 0.25 | 1 | [Accordion](../radix-ui-primitives/radix-ui-react-accordion-accordion.md) |
| 0.25 | 1 | [Menu · @headlessui/react](../tailwindlabs-headlessui/headlessui-react-menu.md) |
| 0.26 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.26 | 1 | [Focusable](../adobe-react-spectrum/react-aria-interactions-focusable.md) |
| 0.26 | 1 | [AcmeElement](../acme-design-system/fixture-feature-lit-base-class-acmeelement.md) |
| 0.26 | 1 | [Typography](../ant-design-ant-design/antd-typography.md) |
| 0.26 | 1 | [MyCustomElement](../tailwindlabs-headlessui/playground-react-mycustomelement.md) |
| 0.27 | 1 | [Table](../ant-design-ant-design/antd-table.md) |
| 0.27 | 1 | [Portal](../tailwindlabs-headlessui/headlessui-react-portal.md) |
| 0.27 | 1 | [SliderThumb](../radix-ui-primitives/radix-ui-react-slider-sliderthumb.md) |
| 0.27 | 1 | [Tooltip](../tailwindlabs-headlessui/headlessui-react-tooltip.md) |
| 0.27 | 1 | [RenderSorter](../tusen-ai-naive-ui/naive-ui-rendersorter.md) |
| 0.27 | 1 | [Collapsible](../radix-ui-primitives/radix-ui-react-collapsible-collapsible.md) |
| 0.27 | 1 | [Dialog](../tailwindlabs-headlessui/headlessui-react-dialog.md) |
| 0.28 | 1 | [RenderFilter](../tusen-ai-naive-ui/naive-ui-renderfilter.md) |
| 0.28 | 1 | [RefResizeObserver](../react-component-resize-observer/rc-component-resize-observer-refresizeobserver.md) |
| 0.28 | 1 | [MenuItems](../tailwindlabs-headlessui/headlessui-react-menuitems.md) |
| 0.28 | 1 | [DropdownGroupHeader](../tusen-ai-naive-ui/naive-ui-dropdowngroupheader.md) |
| 0.28 | 2 | [SelectGroupHeader](../tusen-ai-naive-ui/naive-ui-selectgroupheader.md), [SelectOption](../tusen-ai-naive-ui/naive-ui-selectoption.md) |
| 0.28 | 1 | [NzTreeView · ng-zorro-antd](ng-zorro-antd-components-tree-view-tree-view-nztreeview.md) |
| 0.28 | 3 | [Checkbox](../radix-ui-primitives/radix-ui-react-checkbox-checkbox.md), [Radio](../radix-ui-primitives/radix-ui-react-radio-group-radio.md), [Switch](../radix-ui-primitives/radix-ui-react-switch-switch.md) |
| 0.28 | 2 | [Button](../mui-base-ui/base-ui-react-button.md), [ComboboxClear](../mui-base-ui/base-ui-react-comboboxclear.md) |
| 0.28 | 1 | [ListboxOptions](../tailwindlabs-headlessui/headlessui-react-listboxoptions.md) |
| 0.28 | 1 | [ChipDashed](../leboncoin-spark-android/spark-chipdashed.md) |
| 0.28 | 1 | [MenuMask](../tusen-ai-naive-ui/naive-ui-menumask.md) |
| 0.28 | 1 | [Menu · @headlessui/vue](../tailwindlabs-headlessui/headlessui-vue-menu.md) |
| 0.29 | 1 | [ScrollLock](../huntabyte-bits-ui/bits-ui-scrolllock.md) |
| 0.29 | 5 | [CollapsibleTrigger](../mui-base-ui/base-ui-react-collapsibletrigger.md), [ComboboxChipRemove](../mui-base-ui/base-ui-react-comboboxchipremove.md), [DialogClose](../mui-base-ui/base-ui-react-dialogclose.md), [FilterDropdownClear](../mui-base-ui/base-ui-react-filterdropdownclear.md), [PopoverClose](../mui-base-ui/base-ui-react-popoverclose.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tree-view/tree.ts`
- Read on 2026-12-02
- Fingerprint `5d729bd8908c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
