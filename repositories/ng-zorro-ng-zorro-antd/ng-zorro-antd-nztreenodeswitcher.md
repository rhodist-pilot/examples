---
component: NG-ZORRO/ng-zorro-antd#components/tree/tree-node-switcher.component.ts:NzTreeNodeSwitcher
name: NzTreeNodeSwitcher
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 67.65
dimensions:
  accessibility: null
  api-design: 0.7599
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.1429
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - boolean-input-hygiene
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/tabs/tab-body.component.ts:NzTabBody
  - tusen-ai/naive-ui#src/legacy-transfer/src/TransferList.tsx:TransferList
  - tusen-ai/naive-ui#src/dropdown/src/DropdownOption.tsx:DropdownOption
  - tusen-ai/naive-ui#src/anchor/src/AnchorAdapter.tsx:AnchorAdapter
  - NG-ZORRO/ng-zorro-antd#components/core/form/nz-form-item-feedback-icon.component.ts:NzFormItemFeedbackIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: b32df311a69d
---

# NzTreeNodeSwitcher

[← all components](../../README.md) · 67.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTreeNodeSwitcher
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzTreeNodeSwitcher"]{1.000, 0.760, 0.000, 0.440, 0.595, 0.917, 1.000, 0.143, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 76% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 14%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzShowExpand, nzShowLine, nzExpandedIcon, nzSelectMode, context, isLeaf, isLoading, isExpanded. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default, loading. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 14% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 14% | Every optional input can be left out without breaking the component. | Add defensive access for the 6 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Boolean inputs | API Design | 67% | Booleans that describe one choice between states are a single input listing the states. | Replace mutually exclusive boolean inputs with a single enum: isLeaf / isLoading / isExpanded. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 22% | Raw bundle is 39204 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-tree-node-switcher
├─ nz-icon             when isLoading is false
├─ nz-icon             when isLoading is true
├─ nz-icon             when isShowLineIcon is true
├─ nz-icon             when isShowLineIcon is false
└─ nz-icon             when isLoading is true
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-tree-node-switcher** — Rhodist could not tell what kind of element \<nz-tree-node-switcher> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTreeNodeSwitcher
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTreeNodeSwitcher: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTabBody: [0.82, 0.90]
    TransferList · naive-ui: [0.52, 0.43]
    DropdownOption: [0.40, 0.23]
    AnchorAdapter: [0.30, 0.54]
    NzFormItemFeedbackIcon: [0.30, 0.77]
    NzTreeNodeBuiltinCheckbox: [0.12, 0.49]
    UploadProgress: [0.08, 0.42]
    CollapseTransition: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [NzTabBody](ng-zorro-antd-nztabbody.md) |
| 0.17 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.17 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.18 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.18 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.18 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.19 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.19 | 1 | [CollapseTransition](../tusen-ai-naive-ui/naive-ui-collapsetransition.md) |
| 0.19 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.19 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.19 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.20 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.20 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.20 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |
| 0.20 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.20 | 1 | [TabsButton](../tusen-ai-naive-ui/naive-ui-tabsbutton.md) |
| 0.20 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.20 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.20 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.20 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.20 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.20 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.20 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.20 | 1 | [TransferList · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlist-transferlist.md) |
| 0.20 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.21 | 1 | [Skeleton](../tusen-ai-naive-ui/naive-ui-skeleton.md) |
| 0.21 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.21 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.21 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.21 | 1 | [NzEmptyDefault](ng-zorro-antd-nzemptydefault.md) |
| 0.21 | 2 | [BodyCheckbox](../tusen-ai-naive-ui/naive-ui-bodycheckbox.md), [BodyRadio](../tusen-ai-naive-ui/naive-ui-bodyradio.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tree/tree-node-switcher.component.ts`
- Read on 2026-12-02
- Fingerprint `b32df311a69d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
