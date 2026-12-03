---
component: NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-picker.component.ts:NgAntdColorPicker
name: NgAntdColorPicker
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: null
ownerSource: null
version: 22.2.1
score: 69.33
dimensions:
  accessibility: null
  api-design: 0.9821
  code-quality: 0.9167
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.5952
  resilience: 0.4445
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - import-hygiene
  - input-documentation
  - pluralization
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/slider.component.ts:Slider
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/components/picker.component.ts:Picker
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-preset.component.ts:NgAntdColorPreset
  - leboncoin/spark-web#e2e/components/form/fields/DropdownMultipleField.tsx:DropdownMultipleField
  - ant-design/ant-design#components/color-picker/components/ColorPresets.tsx:ColorPresets
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 16e12f5ffe1e
---

# NgAntdColorPicker

[← all components](../../README.md) · 69.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title NgAntdColorPicker
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NgAntdColorPicker"]{1.000, 0.982, 0.000, 0.569, 0.595, 0.917, 1.000, 0.000, 0.445, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 7 of 7 | 98% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 44%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: value, defaultValue, onNzOnChange, onNzOnChangeComplete, panelRenderHeader, panelRenderFooter, disabledAlpha, disabled, presets. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 93351 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 6 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ng-antd-color-picker
└─ div
   ├─ div
   │  ├─ color-picker
   │  └─ div
   │     ├─ div
   │     │  ├─ color-slider
   │     │  └─ color-slider      when disabledAlpha is false
   │     └─ ng-antd-color-block
   ├─ nz-divider                 when presets is true and presets has items
   └─ ng-antd-color-preset       when presets is true and presets has items
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **ng-antd-color-picker** — Rhodist could not tell what kind of element \<ng-antd-color-picker> is.
- (~) **color-picker** — Rhodist could not tell what kind of element \<color-picker> is.
- (~) **color-slider** — Rhodist could not tell what kind of element \<color-slider> is.
- (~) **color-slider** — Rhodist could not tell what kind of element \<color-slider> is.
- (~) **ng-antd-color-block** — Rhodist could not tell what kind of element \<ng-antd-color-block> is.
- (~) **nz-divider** — Rhodist could not tell what kind of element \<nz-divider> is.
- (~) **ng-antd-color-preset** — Rhodist could not tell what kind of element \<ng-antd-color-preset> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NgAntdColorPicker
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NgAntdColorPicker: [0.93, 0.50] radius: 8, color: #1a7f37
    Slider: [0.82, 0.29]
    Picker: [0.33, 0.44]
    NgAntdColorPreset: [0.31, 0.48]
    DropdownMultipleField: [0.16, 0.10]
    ColorPresets: [0.12, 0.21]
    NzTableSelection: [0.10, 0.48]
    NzTableInnerDefault: [0.10, 0.49]
    NzTableSorters: [0.08, 0.33]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [Slider](ng-zorro-antd-slider.md) |
| 0.34 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.35 | 1 | [NgAntdColorPreset](ng-zorro-antd-ngantdcolorpreset.md) |
| 0.40 | 1 | [DropdownMultipleField](../leboncoin-spark-web/spark-dropdownmultiplefield.md) |
| 0.41 | 1 | [ColorPresets](../ant-design-ant-design/antd-colorpresets.md) |
| 0.42 | 1 | [NzTableSelection](ng-zorro-antd-nztableselection.md) |
| 0.42 | 1 | [NzTableInnerDefault](ng-zorro-antd-nztableinnerdefault.md) |
| 0.42 | 1 | [NzTableSorters](ng-zorro-antd-nztablesorters.md) |
| 0.43 | 1 | [InputField](../leboncoin-spark-web/spark-inputfield.md) |
| 0.43 | 1 | [NzOptionItem](ng-zorro-antd-nzoptionitem.md) |
| 0.43 | 1 | [NzCheckList](ng-zorro-antd-nzchecklist.md) |
| 0.43 | 1 | [NzSubmenuNoneInlineChild](ng-zorro-antd-nzsubmenunoneinlinechild.md) |
| 0.43 | 1 | [DropdownField](../leboncoin-spark-web/spark-dropdownfield.md) |
| 0.44 | 1 | [NzColorPicker](ng-zorro-antd-nzcolorpicker.md) |
| 0.44 | 1 | [NzPaginationDefault](ng-zorro-antd-nzpaginationdefault.md) |
| 0.44 | 1 | [InnerPopup](ng-zorro-antd-innerpopup.md) |
| 0.44 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.44 | 1 | [TabsRoot](../mui-base-ui/base-ui-react-tabsroot.md) |
| 0.44 | 1 | [NzOptionContainer](ng-zorro-antd-nzoptioncontainer.md) |
| 0.44 | 1 | [ToggleGroup](../mui-base-ui/base-ui-react-togglegroup.md) |
| 0.44 | 1 | [Drawer · antd](../ant-design-ant-design/antd-drawer.md) |
| 0.44 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.44 | 1 | [CheckboxGroup](../leboncoin-spark-web/spark-ui-components-checkboxgroup.md) |
| 0.44 | 1 | [Group](../ant-design-ant-design/antd-components-checkbox-group-group.md) |
| 0.44 | 1 | [Drawer · @spark-ui/components](../leboncoin-spark-web/spark-ui-components-drawer.md) |
| 0.45 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.45 | 1 | [Transfer.Operation](../ant-design-ant-design/antd-transfer-operation.md) |
| 0.45 | 1 | [Dialog](../leboncoin-spark-web/spark-ui-components-dialog.md) |
| 0.45 | 1 | [MenuCheckboxItem](../mui-base-ui/base-ui-react-menucheckboxitem.md) |
| 0.45 | 1 | [CollapsibleRoot](../mui-base-ui/base-ui-react-collapsibleroot.md) |
| 0.45 | 1 | [MenuRadioGroupPlain](../mui-base-ui/base-ui-react-menuradiogroupplain.md) |
| 0.45 | 1 | [NzFloatButtonGroup](ng-zorro-antd-nzfloatbuttongroup.md) |
| 0.45 | 1 | [NzTreeNodeSwitcher](ng-zorro-antd-nztreenodeswitcher.md) |
| 0.45 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.45 | 1 | [Checkbox](../tailwindlabs-headlessui/headlessui-react-checkbox.md) |
| 0.45 | 1 | [GradientColorSlider](../ant-design-ant-design/antd-gradientcolorslider.md) |
| 0.45 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.45 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.45 | 2 | [IconToggleButtonContrast](../leboncoin-spark-android/spark-icontogglebuttoncontrast.md), [IconToggleButtonFilled](../leboncoin-spark-android/spark-icontogglebuttonfilled.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/color-picker/src/ng-antd-color-picker.component.ts`
- Read on 2026-12-02
- Fingerprint `16e12f5ffe1e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
