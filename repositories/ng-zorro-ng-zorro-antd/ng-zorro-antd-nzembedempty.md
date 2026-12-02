---
component: NG-ZORRO/ng-zorro-antd#components/empty/embed-empty.component.ts:NzEmbedEmpty
name: NzEmbedEmpty
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 65.81
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.3186
  resilience: 0
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/App.vue:App
  - tusen-ai/naive-ui#src/data-table/src/TableParts/SelectionMenu.tsx:SelectionMenu
  - NG-ZORRO/ng-zorro-antd#components/core/form/nz-form-item-feedback-icon.component.ts:NzFormItemFeedbackIcon
  - NG-ZORRO/ng-zorro-antd#components/select/select-placeholder.component.ts:NzSelectPlaceholder
  - tusen-ai/naive-ui#src/dropdown/src/DropdownGroup.tsx:DropdownGroup
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 43b06f00f4f7
---

# NzEmbedEmpty

[← all components](../../README.md) · 65.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzEmbedEmpty
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzEmbedEmpty"]{1.000, 0.800, 0.000, 0.440, 0.319, 0.938, 1.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 44%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 32%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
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
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzComponentName, specificContent. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 92191 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 15752 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 1 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-empty  when size is 'normal'
nz-empty  when size is not 'normal' and size is 'small'
nz-empty  when size is not 'normal' and size is not 'small'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-empty** — Rhodist could not tell what kind of element \<nz-empty> is.
- (~) **nz-empty** — Rhodist could not tell what kind of element \<nz-empty> is.
- (~) **nz-empty** — Rhodist could not tell what kind of element \<nz-empty> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzEmbedEmpty
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzEmbedEmpty: [0.93, 0.50] radius: 8, color: #1a7f37
    App: [0.82, 0.20]
    SelectionMenu: [0.34, 0.47]
    NzFormItemFeedbackIcon: [0.29, 0.83]
    NzSelectPlaceholder: [0.26, 0.90]
    DropdownGroup: [0.25, 0.37]
    NzListEmpty: [0.21, 0.50]
    FormItemCol +3 tied: [0.08, 0.53]
    ImageIcon: [0.08, 0.29]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [App](../tailwindlabs-headlessui/playground-vue-app.md) |
| 0.22 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.22 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.22 | 1 | [NzSelectPlaceholder](ng-zorro-antd-nzselectplaceholder.md) |
| 0.23 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.23 | 1 | [NzListEmpty](ng-zorro-antd-nzlistempty.md) |
| 0.23 | 4 | [FormItemCol](../tusen-ai-naive-ui/naive-ui-formitemcol.md), [FormItemGridItem](../tusen-ai-naive-ui/naive-ui-formitemgriditem.md), [FormItemRow](../tusen-ai-naive-ui/naive-ui-formitemrow.md), [Tooltip](../tusen-ai-naive-ui/naive-ui-tooltip.md) |
| 0.23 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.23 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.23 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.23 | 1 | [BaseAnchor](../tusen-ai-naive-ui/naive-ui-baseanchor.md) |
| 0.23 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.23 | 1 | [NzGraphDefs](ng-zorro-antd-nzgraphdefs.md) |
| 0.23 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.23 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.23 | 1 | [AnchorAdapter](../tusen-ai-naive-ui/naive-ui-anchoradapter.md) |
| 0.23 | 1 | [PortalGroup](../tailwindlabs-headlessui/headlessui-react-portalgroup.md) |
| 0.23 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.23 | 1 | [ListboxSelectedOption](../tailwindlabs-headlessui/headlessui-react-listboxselectedoption.md) |
| 0.24 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.24 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.24 | 1 | [NavigationMenuContent](../mui-base-ui/base-ui-react-navigationmenucontent.md) |
| 0.24 | 1 | [Menu.Separator](../leboncoin-spark-web/spark-ui-components-menu-separator.md) |
| 0.24 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.25 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.25 | 1 | [CheckboxLabel](../leboncoin-spark-web/spark-ui-components-checkboxlabel.md) |
| 0.25 | 1 | [CollapseItemContent](../tusen-ai-naive-ui/naive-ui-collapseitemcontent.md) |
| 0.25 | 1 | [ScrollAreaScrollbarVisible](../huntabyte-bits-ui/bits-ui-scrollareascrollbarvisible.md) |
| 0.25 | 1 | [NzEmptySimple](ng-zorro-antd-nzemptysimple.md) |
| 0.25 | 1 | [PopperContent](../huntabyte-bits-ui/bits-ui-poppercontent.md) |
| 0.25 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.25 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/empty/embed-empty.component.ts`
- Read on 2026-12-02
- Fingerprint `43b06f00f4f7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
