---
component: NG-ZORRO/ng-zorro-antd#components/modal/modal-close.component.ts:NzModalClose
name: NzModalClose
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 83.23
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8512
  resilience: null
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 10
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/accessible-icon/page.tsx:Page
  - tailwindlabs/headlessui#playgrounds/react/components/button.tsx:Button
  - huntabyte/bits-ui#docs/src/lib/components/copy-code-button.svelte:CopyCodeButton
  - tailwindlabs/headlessui#playgrounds/vue/src/components/Button.vue:Button
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxClearButton.tsx:Combobox.ClearButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 43ff95fa1e8c
---

# NzModalClose

[← all components](../../README.md) · 83.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzModalClose
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzModalClose"]{1.000, 1.000, 1.000, 0.000, 0.769, 0.851, 0.938, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 7 of 7 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button         name "Close"  ·  aria-label="Close"
└─ span
   └─ nz-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzModalClose
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzModalClose: [0.93, 0.50] radius: 8, color: #1a7f37
    Page: [0.82, 0.10]
    Button · playground-react: [0.38, 0.13]
    CopyCodeButton: [0.33, 0.13]
    Button · playground-vue: [0.22, 0.32]
    Combobox.ClearButton: [0.18, 0.44]
    AddButton: [0.17, 0.17]
    InputGroup.ClearButton: [0.14, 0.50]
    ProgressTrackerAccessibilityUIControl: [0.08, 0.36]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.20 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.21 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.22 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.23 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.23 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.24 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.24 | 1 | [ProgressTrackerAccessibilityUIControl](../leboncoin-spark-ios/spark-progresstrackeraccessibilityuicontrol.md) |
| 0.24 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.25 | 1 | [Button · docs](../huntabyte-bits-ui/docs-docs-src-lib-components-ui-button-button-button.md) |
| 0.25 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.26 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.27 | 1 | [SparkUICheckbox](../leboncoin-spark-ios/spark-sparkuicheckbox.md) |
| 0.27 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.27 | 1 | [TabSegmentUIControl](../leboncoin-spark-ios/spark-tabsegmentuicontrol.md) |
| 0.27 | 1 | [NzSkeletonElementImage](ng-zorro-antd-nzskeletonelementimage.md) |
| 0.28 | 1 | [Button · antd](../ant-design-ant-design/antd-button.md) |
| 0.28 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.28 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.28 | 1 | [SparkUISwitch](../leboncoin-spark-ios/spark-sparkuiswitch.md) |
| 0.28 | 1 | [TabItemViewDeprecated](../leboncoin-spark-ios/sparkcomponenttab-tabitemviewdeprecated.md) |
| 0.29 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.29 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.29 | 1 | [CollapsibleTrigger](../radix-ui-primitives/radix-ui-react-collapsible-collapsibletrigger.md) |
| 0.29 | 1 | [CollapsibleForceMountTest](../sveltejs-kit/tests-collapsibleforcemounttest.md) |
| 0.29 | 1 | [CollapsibleTest](../sveltejs-kit/tests-collapsibletest.md) |
| 0.29 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.29 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.29 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.29 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.29 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.29 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.29 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.29 | 1 | [MenuItemIndicator](../radix-ui-primitives/radix-ui-react-menu-menuitemindicator.md) |
| 0.30 | 1 | [ProgressTrackerUIControl](../leboncoin-spark-ios/spark-progresstrackeruicontrol.md) |
| 0.30 | 2 | [DialogTrigger](../radix-ui-primitives/radix-ui-react-dialog-dialogtrigger.md), [PopoverTrigger](../radix-ui-primitives/radix-ui-react-popover-popovertrigger.md) |
| 0.30 | 1 | [SortButton](../tusen-ai-naive-ui/naive-ui-sortbutton.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/modal/modal-close.component.ts`
- Read on 2026-12-02
- Fingerprint `43ff95fa1e8c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
