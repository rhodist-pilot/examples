---
component: NG-ZORRO/ng-zorro-antd#components/list/list-item-meta-cell.ts:NzListItemMetaAvatar
name: NzListItemMetaAvatar
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 67.73
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.488
  resilience: 0
  security: 1
  testing: 0.44
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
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
  - tusen-ai/naive-ui#src/upload/src/UploadFileList.tsx:UploadFileList
  - NG-ZORRO/ng-zorro-antd#components/dropdown/dropdown-menu.component.ts:NzDropdownMenu
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-meta-cell.ts:NzListItemMetaDescription
  - tusen-ai/naive-ui#src/input/src/InputGroupLabel.tsx:InputGroupLabel
  - tusen-ai/naive-ui#src/notification/src/NotificationContainer.tsx:NotificationContainer
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f11b567e477b
---

# NzListItemMetaAvatar

[← all components](../../README.md) · 67.7 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzListItemMetaAvatar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzListItemMetaAvatar"]{1.000, 0.800, 0.000, 0.440, 0.488, 0.938, 1.000, 0.000, 1.000, 1.000, 1.000}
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
| Performance | 0.05 | 60% | 2 of 5 | 49%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzSrc. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 57001 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Compressed bundle size | Performance | 49% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 10333 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 2 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ nz-avatar   when nzSrc is true
└─ ng-content  slot: default  ·  when nzSrc is false
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-avatar** — Rhodist could not tell what kind of element \<nz-avatar> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzListItemMetaAvatar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzListItemMetaAvatar: [0.93, 0.50] radius: 8, color: #1a7f37
    UploadFileList: [0.82, 0.46]
    NzDropdownMenu: [0.47, 0.69]
    NzListItemMetaDescription: [0.40, 0.72]
    InputGroupLabel: [0.19, 0.33]
    NotificationContainer: [0.15, 0.25]
    A +3 tied: [0.15, 0.59]
    Message: [0.08, 0.10]
    Steps: [0.08, 0.12]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.09 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.11 | 1 | [NzDropdownMenu](ng-zorro-antd-nzdropdownmenu.md) |
| 0.12 | 1 | [NzListItemMetaDescription](ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.13 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.14 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.14 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.14 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.14 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.14 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.15 | 1 | [Row](../tusen-ai-naive-ui/naive-ui-row.md) |
| 0.15 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.15 | 1 | [FooterCol](ng-zorro-antd-footercol.md) |
| 0.15 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.15 | 1 | [DropdownDivider](../tusen-ai-naive-ui/naive-ui-dropdowndivider.md) |
| 0.16 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.16 | 1 | [Icon](../leboncoin-spark-web/spark-ui-components-icon.md) |
| 0.16 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.16 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.16 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.16 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.16 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.17 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.17 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.17 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.17 | 1 | [DatePicker](../tusen-ai-naive-ui/naive-ui-datepicker.md) |
| 0.17 | 1 | [ToggleButton](../tusen-ai-naive-ui/naive-ui-togglebutton.md) |
| 0.17 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.17 | 1 | [Wave](../tusen-ai-naive-ui/naive-ui-wave.md) |
| 0.17 | 1 | [FormFieldDynamicUIView](../leboncoin-spark-ios/spark-formfielddynamicuiview.md) |
| 0.17 | 1 | [InputOTP.Group](../leboncoin-spark-web/spark-ui-components-inputotp-group.md) |
| 0.18 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.18 | 1 | [Clear](../tusen-ai-naive-ui/naive-ui-clear.md) |
| 0.18 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.18 | 1 | [InputOTP.Separator](../leboncoin-spark-web/spark-ui-components-inputotp-separator.md) |
| 0.18 | 1 | [NzMessageContainer](ng-zorro-antd-nzmessagecontainer.md) |
| 0.18 | 1 | [Disclosure](../tailwindlabs-headlessui/playground-vue-disclosure.md) |
| 0.18 | 1 | [Stepper.Input](../leboncoin-spark-web/spark-ui-components-stepper-input.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/list/list-item-meta-cell.ts`
- Read on 2026-12-02
- Fingerprint `f11b567e477b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
