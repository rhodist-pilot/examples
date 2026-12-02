---
component: NG-ZORRO/ng-zorro-antd#components/typography/text-edit.component.ts:NzTextEdit
name: NzTextEdit
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 68.33
dimensions:
  accessibility: 0.5294
  api-design: 0.8889
  code-quality: 0.9375
  composition: 0.6
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.3082
  resilience: 0.3
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - form-field-name
  - form-integration
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/typography/text-copy.component.ts:NzTextCopy
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/header/searchbar.component.ts:Searchbar
  - NG-ZORRO/ng-zorro-antd#components/rate/rate-item.component.ts:NzRateItem
  - leboncoin/spark-android#spark/src/main/kotlin/com/adevinta/spark/components/navigation/UpNavigationIcon.kt:UpNavigationIcon
  - NG-ZORRO/ng-zorro-antd#components/select/select-clear.component.ts:NzSelectClear
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1f3108627697
---

# NzTextEdit

[← all components](../../README.md) · 68.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzTextEdit
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzTextEdit"]{0.529, 1.000, 0.889, 0.000, 0.769, 0.308, 0.938, 1.000, 0.300, 0.600, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 53%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 89% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 2 of 5 | 31%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 30%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: text, icon, tooltip, onStartEditing, onEndEditing. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 217462 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 33193 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 12 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 3 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
textarea    when editing is true  ·  onBlur
button      when editing is true
└─ nz-icon
button      when editing is false
└─ nz-icon
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **textarea** — Interactive, with no accessible name.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.
- (!) **button** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzTextEdit
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzTextEdit: [0.93, 0.50] radius: 8, color: #1a7f37
    NzTextCopy: [0.82, 0.53]
    Searchbar: [0.38, 0.45]
    NzRateItem: [0.34, 0.59]
    UpNavigationIcon: [0.27, 0.90]
    NzSelectClear: [0.19, 0.52]
    HiddenInput: [0.18, 0.50]
    SparkSelectTrailingIcon: [0.13, 0.89]
    Input · dumi: [0.08, 0.53]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.39 | 1 | [NzTextCopy](ng-zorro-antd-nztextcopy.md) |
| 0.41 | 1 | [Searchbar](ng-zorro-antd-searchbar.md) |
| 0.42 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.42 | 1 | [UpNavigationIcon](../leboncoin-spark-android/spark-upnavigationicon.md) |
| 0.42 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.42 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.43 | 1 | [SparkSelectTrailingIcon](../leboncoin-spark-android/spark-sparkselecttrailingicon.md) |
| 0.43 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.43 | 2 | [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-codemirror.md), [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-codemirror.md) |
| 0.43 | 1 | [RangeFields](../leboncoin-spark-android/spark-catalog-rangefields.md) |
| 0.43 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.44 | 1 | [TooltipTrigger](../radix-ui-primitives/radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.44 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.44 | 1 | [NzColorFormat](ng-zorro-antd-nzcolorformat.md) |
| 0.44 | 1 | [RepeatableIconButton](../leboncoin-spark-android/spark-repeatableiconbutton.md) |
| 0.44 | 1 | [NzInputOtp](ng-zorro-antd-nzinputotp.md) |
| 0.45 | 1 | [ConfigedCheckbox](../leboncoin-spark-android/spark-catalog-configedcheckbox.md) |
| 0.45 | 2 | [DialogClose](../radix-ui-primitives/radix-ui-react-dialog-dialogclose.md), [PopoverClose](../radix-ui-primitives/radix-ui-react-popover-popoverclose.md) |
| 0.46 | 1 | [TextEditorUIView](../leboncoin-spark-ios/spark-texteditoruiview.md) |
| 0.46 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.46 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.46 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.46 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.46 | 1 | [Button](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.46 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |
| 0.46 | 1 | [CollapsibleReplacementTest](../sveltejs-kit/tests-collapsiblereplacementtest.md) |
| 0.46 | 1 | [TextFieldUIView](../leboncoin-spark-ios/spark-textfielduiview.md) |
| 0.46 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.47 | 1 | [TextFieldWithButton](../leboncoin-spark-android/spark-catalog-textfieldwithbutton.md) |
| 0.47 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.47 | 1 | [Toggle](../radix-ui-primitives/radix-ui-react-toggle-toggle.md) |
| 0.47 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.47 | 2 | [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackpreview.md), [SandpackPreview · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackpreview.md) |
| 0.47 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.47 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.47 | 1 | [CloseIconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-dialog-modalscaffold-f93cdaf2-closeiconbutton.md) |
| 0.47 | 1 | [SnackbarAction](../leboncoin-spark-android/spark-snackbaraction.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/typography/text-edit.component.ts`
- Read on 2026-12-02
- Fingerprint `1f3108627697`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
