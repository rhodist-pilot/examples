---
component: NG-ZORRO/ng-zorro-antd#components/switch/switch.component.ts:NzSwitch
name: NzSwitch
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 68.35
dimensions:
  accessibility: 0.5625
  api-design: 0.8286
  code-quality: 0.8542
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.5
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - labels-from-page
  - loading-state-handling
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/button/button.component.ts:NzButton
  - NG-ZORRO/ng-zorro-antd#components/radio/radio.component.ts:NzRadio
  - ant-design/ant-design#components/button/Button.tsx:Button
  - NG-ZORRO/ng-zorro-antd#components/spin/spin.component.ts:NzSpin
  - NG-ZORRO/ng-zorro-antd#components/empty/empty.component.ts:NzEmpty
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: 85cb5fff643e
---

# NzSwitch

[← all components](../../README.md) · 68.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSwitch
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSwitch"]{0.563, 1.000, 0.829, 0.000, 0.569, 0.595, 0.854, 1.000, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 83% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 85% |
| Dependencies | 0.07 | 70% | 3 of 3 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzLoading, nzDisabled, nzControl, nzCheckedChildren, nzUnCheckedChildren, nzSize, nzId. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 11 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 57% | Every input declares its type. | Add types to every public input. Untyped: nzLoading, nzDisabled, nzControl. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 54% | The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
button
├─ span
│  └─ nz-icon  when nzLoading is true
├─ span
└─ div
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **button** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSwitch
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSwitch: [0.93, 0.50] radius: 8, color: #1a7f37
    NzButton: [0.82, 0.80]
    NzRadio: [0.21, 0.51]
    Button · antd: [0.21, 0.90]
    NzSpin: [0.20, 0.60]
    NzEmpty: [0.19, 0.60]
    NzSpace: [0.18, 0.49]
    NzModalClose: [0.16, 0.88]
    NzMenuItem: [0.08, 0.38]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.36 | 1 | [NzRadio](ng-zorro-antd-nzradio.md) |
| 0.36 | 1 | [Button · antd](../ant-design-ant-design/antd-button.md) |
| 0.36 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.36 | 1 | [NzEmpty](ng-zorro-antd-nzempty.md) |
| 0.37 | 1 | [NzSpace](ng-zorro-antd-nzspace.md) |
| 0.37 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.38 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.39 | 1 | [NzCheckbox](ng-zorro-antd-nzcheckbox.md) |
| 0.39 | 1 | [NzCronExpression](ng-zorro-antd-nzcronexpression.md) |
| 0.39 | 1 | [NzStatistic](ng-zorro-antd-nzstatistic.md) |
| 0.39 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.40 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.40 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.40 | 1 | [NzPopconfirm](ng-zorro-antd-nzpopconfirm.md) |
| 0.41 | 1 | [CheckboxGroupUIView](../leboncoin-spark-ios/spark-checkboxgroupuiview.md) |
| 0.41 | 1 | [CheckboxUIView](../leboncoin-spark-ios/spark-checkboxuiview.md) |
| 0.41 | 1 | [NzTextCopy](ng-zorro-antd-nztextcopy.md) |
| 0.41 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.41 | 1 | [NzStep](ng-zorro-antd-nzstep.md) |
| 0.41 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.41 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.41 | 1 | [Radio](../ant-design-ant-design/antd-radio.md) |
| 0.41 | 1 | [NzSegmentedItem](ng-zorro-antd-nzsegmenteditem.md) |
| 0.42 | 1 | [SparkUICheckbox](../leboncoin-spark-ios/spark-sparkuicheckbox.md) |
| 0.42 | 1 | [NzCodeEditor](ng-zorro-antd-nzcodeeditor.md) |
| 0.42 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.42 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.42 | 1 | [NzCardMeta](ng-zorro-antd-nzcardmeta.md) |
| 0.42 | 1 | [NzPageHeader](ng-zorro-antd-nzpageheader.md) |
| 0.42 | 1 | [NzDivider](ng-zorro-antd-nzdivider.md) |
| 0.42 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.42 | 1 | [SparkUIChip](../leboncoin-spark-ios/spark-sparkuichip.md) |
| 0.42 | 1 | [InputGroup.ClearButton](../leboncoin-spark-web/spark-ui-components-inputgroup-clearbutton.md) |
| 0.42 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.42 | 1 | [Avatar](../radix-ui-primitives/radix-ui-react-avatar-avatar.md) |
| 0.42 | 1 | [NzCascaderOption](ng-zorro-antd-nzcascaderoption.md) |
| 0.42 | 1 | [Combobox.ClearButton](../leboncoin-spark-web/spark-ui-components-combobox-clearbutton.md) |
| 0.42 | 1 | [NzBadge](ng-zorro-antd-nzbadge.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/switch/switch.component.ts`
- Read on 2026-12-02
- Fingerprint `85cb5fff643e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
