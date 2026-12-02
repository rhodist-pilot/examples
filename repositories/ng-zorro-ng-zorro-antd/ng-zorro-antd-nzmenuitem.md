---
component: NG-ZORRO/ng-zorro-antd#components/menu/menu-item.component.ts:NzMenuItem
name: NzMenuItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 65.75
dimensions:
  accessibility: 0.3333
  api-design: 0.6333
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8754
  resilience: 0.4167
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - loading-state-handling
  - semantic-elements
  - state-coverage
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/upload/upload-btn.component.ts:NzUploadBtn
  - NG-ZORRO/ng-zorro-antd#components/radio/radio-group.component.ts:NzRadioGroup
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemExtra
  - NG-ZORRO/ng-zorro-antd#components/alert/alert-marquee.component.ts:NzAlertMarquee
  - NG-ZORRO/ng-zorro-antd#components/form/form-label.component.ts:NzFormLabel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 27ad7865615d
---

# NzMenuItem

[← all components](../../README.md) · 65.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzMenuItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzMenuItem"]{0.333, 1.000, 0.633, 0.000, 0.569, 0.875, 0.938, 1.000, 0.417, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 63%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 42%, below threshold |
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
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzPaddingLeft, nzDisabled, nzSelected, nzDanger, nzMatchRouterExact, nzMatchRouter. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Typed inputs | API Design | 17% | Every input declares its type. | Add types to every public input. Untyped: nzDisabled, nzSelected, nzDanger, nzMatchRouterExact, nzMatchRouter. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
[nz-menu-item]
└─ span
   └─ ng-content  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **\[nz-menu-item]** — Responds to pointer input but not to the keyboard.
- (~) **\[nz-menu-item]** — Rhodist could not tell what kind of element <\[nz-menu-item]> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzMenuItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzMenuItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzUploadBtn: [0.82, 0.45]
    NzRadioGroup: [0.42, 0.65]
    NzListItemExtra: [0.39, 0.64]
    NzAlertMarquee: [0.23, 0.90]
    NzFormLabel: [0.19, 0.47]
    NzCheckboxGroup: [0.12, 0.74]
    InfiniteScroll: [0.10, 0.46]
    NzSpin: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.29 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.29 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |
| 0.29 | 1 | [NzAlertMarquee](ng-zorro-antd-nzalertmarquee.md) |
| 0.30 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.30 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.30 | 1 | [InfiniteScroll](../tusen-ai-naive-ui/naive-ui-infinitescroll.md) |
| 0.30 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.30 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.30 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.30 | 1 | [NzTreeNodeOption](ng-zorro-antd-nztreenodeoption.md) |
| 0.30 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.31 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.31 | 1 | [NzTreeNodeCheckbox](ng-zorro-antd-nztreenodecheckbox.md) |
| 0.31 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.31 | 1 | [NzFormItem](ng-zorro-antd-nzformitem.md) |
| 0.31 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.31 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.31 | 11 | [NzAvatarGroup](ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](ng-zorro-antd-nzchecklistbutton.md), [NzContent](ng-zorro-antd-nzcontent.md), [NzFooter](ng-zorro-antd-nzfooter.md), [NzFormSplit](ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.31 | 1 | [NzTreeNodeBuiltinCheckbox](ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.31 | 1 | [NzStatisticContentValue](ng-zorro-antd-nzstatisticcontentvalue.md) |
| 0.32 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.32 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.32 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.32 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.32 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.32 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.32 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 11. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/menu/menu-item.component.ts`
- Read on 2026-12-02
- Fingerprint `27ad7865615d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
