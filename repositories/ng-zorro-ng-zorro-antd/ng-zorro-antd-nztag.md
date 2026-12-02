---
component: NG-ZORRO/ng-zorro-antd#components/tag/tag.component.ts:NzTag
name: NzTag
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 70.04
dimensions:
  accessibility: 0.3333
  api-design: 0.8472
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8543
  resilience: 0.8333
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - semantic-elements
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/select-clear.component.ts:NzSelectClear
  - NG-ZORRO/ng-zorro-antd#components/space/space-compact.component.ts:NzSpaceCompact
  - ant-design/ant-design#components/input/Password.tsx:Input.Password
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/Deprecated/SwiftUI/Public/Button/ButtonView.swift:ButtonView
  - NG-ZORRO/ng-zorro-antd#components/resizable/resize-handle.component.ts:NzResizeHandle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f7849d9e93f0
---

# NzTag

[← all components](../../README.md) · 70.0 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTag
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTag"]{0.333, 1.000, 0.847, 0.000, 0.569, 0.854, 0.938, 1.000, 0.833, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 85% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 85% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 83% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzMode, nzColor, nzChecked, nzBordered, onNzOnClose, onNzCheckedChange. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Typed inputs | API Design | 67% | Every input declares its type. | Add types to every public input. Untyped: nzChecked, nzBordered. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 2 interactive, 1 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-tag
├─ ng-content  slot: default
└─ nz-icon     when nzMode is 'closeable'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-tag** — Responds to pointer input but not to the keyboard.
- (~) **nz-tag** — Rhodist could not tell what kind of element \<nz-tag> is.
- (!) **nz-icon** — Interactive, with no accessible name.
- (!) **nz-icon** — Responds to pointer input but not to the keyboard.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTag
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTag: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelectClear: [0.82, 0.44]
    NzSpaceCompact: [0.43, 0.83]
    Input.Password: [0.41, 0.70]
    ButtonView: [0.23, 0.34]
    NzResizeHandle: [0.13, 0.66]
    NzCollapse: [0.13, 0.90]
    NgAntdColorBlock: [0.12, 0.38]
    IconButtonView: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.35 | 1 | [NzSpaceCompact](ng-zorro-antd-nzspacecompact.md) |
| 0.35 | 1 | [Input.Password](../ant-design-ant-design/antd-input-password.md) |
| 0.36 | 1 | [ButtonView](../leboncoin-spark-ios/sparkcomponentbutton-buttonview.md) |
| 0.37 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.37 | 1 | [NzCollapse](ng-zorro-antd-nzcollapse.md) |
| 0.37 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.37 | 1 | [IconButtonView](../leboncoin-spark-ios/sparkcomponentbutton-iconbuttonview.md) |
| 0.37 | 1 | [NzSteps](ng-zorro-antd-nzsteps.md) |
| 0.38 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.38 | 1 | [NzLayout](ng-zorro-antd-nzlayout.md) |
| 0.38 | 1 | [NzSubMenuTitle](ng-zorro-antd-nzsubmenutitle.md) |
| 0.38 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.39 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.39 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.39 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.39 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.39 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.39 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.39 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.39 | 1 | [NzCountdown](ng-zorro-antd-nzcountdown.md) |
| 0.40 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.40 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.40 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.40 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.40 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.40 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.40 | 1 | [Layout](../ant-design-ant-design/antd-layout.md) |
| 0.40 | 2 | [ColorAlphaInput](../ant-design-ant-design/antd-coloralphainput.md), [ColorHexInput](../ant-design-ant-design/antd-colorhexinput.md) |
| 0.40 | 1 | [ProgressTracker](../leboncoin-spark-web/spark-ui-components-progresstracker.md) |
| 0.40 | 1 | [NzSelectItem](ng-zorro-antd-nzselectitem.md) |
| 0.40 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.40 | 1 | [StatisticTimer](../ant-design-ant-design/antd-statistictimer.md) |
| 0.41 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.41 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.41 | 1 | [NzBreadCrumb](ng-zorro-antd-nzbreadcrumb.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tag/tag.component.ts`
- Read on 2026-12-02
- Fingerprint `f7849d9e93f0`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
