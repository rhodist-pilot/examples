---
component: ant-design/x#es/sender/components/TextArea.js:TextArea
name: TextArea
repository: ant-design/x
origin: installed
owner: null
ownerSource: null
version: 2.10.0
score: 69.1
dimensions:
  accessibility: 1
  api-design: 1
  code-quality: 0.8042
  composition: 0.375
  dependencies: 1
  documentation: 0.2
  i18n: null
  performance: 0.5
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - import-hygiene
  - simple-functions
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuItem
  - ant-design/ant-design#components/date-picker/PickerButton.tsx:PickerButton
  - ant-design/ant-design#components/color-picker/components/PanelPresets.tsx:PanelPresets
  - leboncoin/spark-android#spark-catalog/src/main/kotlin/com/adevinta/spark/catalog/scenarios/components/IconButtonScenarios.kt:IconButtonBellShakeScenario
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadItemDeleteTrigger.tsx:FileUpload.ItemDeleteTrigger
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 51f16a7ae8ce
---

# TextArea

[← all components](../../README.md) · 69.1 · react · ant-design/x

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title TextArea
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["TextArea"]{1.000, 1.000, 1.000, 0.200, 0.000, 0.500, 0.804, 1.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 1 of 5 | 20%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 80% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 13 runtime dependencies against a threshold of 3. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
InputTextArea  onKeyUp onKeyDown onFocus onBlur
```

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [Sender](ant-design-x-sender.md) | 59.3 |

## How it compares

```mermaid
quadrantChart
    title TextArea
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    TextArea: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem: [0.82, 0.19]
    PickerButton: [0.64, 0.52]
    PanelPresets: [0.63, 0.13]
    IconButtonBellShakeScenario: [0.55, 0.30]
    FileUpload.ItemDeleteTrigger +1 tied: [0.50, 0.74]
    CloseButton: [0.39, 0.30]
    Steps: [0.08, 0.36]
    ActionButton: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.19 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.19 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.20 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.20 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.21 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.24 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.24 | 1 | [ActionButton](ant-design-x-actionbutton.md) |
| 0.24 | 1 | [ComponentItemWidthPreview](../leboncoin-spark-android/spark-catalog-componentitemwidthpreview.md) |
| 0.24 | 1 | [Input](../umijs-dumi/dumi-input.md) |
| 0.24 | 2 | [NormalCancelBtn](../ant-design-ant-design/antd-normalcancelbtn.md), [NormalOkBtn](../ant-design-ant-design/antd-normalokbtn.md) |
| 0.24 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.26 | 26 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 20 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 26. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `es/sender/components/TextArea.js`
- Read on 2026-12-02
- Fingerprint `51f16a7ae8ce`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
