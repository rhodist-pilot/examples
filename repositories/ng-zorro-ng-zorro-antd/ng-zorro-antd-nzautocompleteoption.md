---
component: NG-ZORRO/ng-zorro-antd#components/auto-complete/autocomplete-option.component.ts:NzAutocompleteOption
name: NzAutocompleteOption
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 75.31
dimensions:
  accessibility: 0.8333
  api-design: 0.8222
  code-quality: 0.9375
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8754
  resilience: 0.3
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - acme/design-system#feature-barrel-compound/src/Menu/MenuItem.tsx:MenuItem
  - tusen-ai/naive-ui#src/menu/src/MenuOption.tsx:NMenuOption
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListNextButton.tsx:ScrollingList.NextButton
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListPrevButton.tsx:ScrollingList.PrevButton
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/menu/menu.ts:MenuItem
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c33b9a7e5f1a
---

# NzAutocompleteOption

[← all components](../../README.md) · 75.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzAutocompleteOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzAutocompleteOption"]{0.833, 1.000, 0.822, 0.000, 0.600, 0.875, 0.938, 1.000, 0.300, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 6 | 83% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 82% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 4 of 5 | 88% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 30%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValue, nzLabel, nzDisabled, onSelectionChange, onMouseEntered. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 33% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
nz-auto-option    role="menuitem"  ·  aria-selected="(dynamic)"  ·  aria-disabled="(dynamic)"
└─ div
   └─ ng-content  slot: default
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-auto-option** — Responds to pointer input but not to the keyboard.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzAutocompleteOption
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzAutocompleteOption: [0.93, 0.50] radius: 8, color: #1a7f37
    MenuItem · fixture/feature-barrel-compound: [0.82, 0.36]
    NMenuOption: [0.46, 0.18]
    ScrollingList.NextButton +1 tied: [0.26, 0.35]
    MenuItem · headlessui/vue: [0.16, 0.71]
    NgAntdColorBlock: [0.14, 0.24]
    WaTab: [0.13, 0.80]
    NzSelectClear: [0.12, 0.28]
    NzUploadBtn: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.37 | 1 | [MenuItem · @fixture/feature-barrel-compound](../acme-design-system/fixture-feature-barrel-compound-menuitem.md) |
| 0.40 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.42 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.43 | 1 | [MenuItem · @headlessui/vue](../tailwindlabs-headlessui/headlessui-vue-menuitem.md) |
| 0.43 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.43 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.43 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.44 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.44 | 1 | [NzThead](ng-zorro-antd-nzthead.md) |
| 0.44 | 1 | [ActionButton · @ant-design/x](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.44 | 1 | [NzFilterTrigger](ng-zorro-antd-nzfiltertrigger.md) |
| 0.45 | 1 | [NzTextCopy](ng-zorro-antd-nztextcopy.md) |
| 0.45 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.45 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.45 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.45 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.45 | 1 | [CdkTable](../angular-components/angular-cdk-cdktable.md) |
| 0.45 | 1 | [Picker](ng-zorro-antd-picker.md) |
| 0.45 | 1 | [WaResizeObserver](../shoelace-style-webawesome/awesome-me-webawesome-waresizeobserver.md) |
| 0.45 | 1 | [Button](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.45 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.45 | 1 | [Tab](../leboncoin-spark-android/spark-tab.md) |
| 0.45 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.45 | 1 | [IconButton](../leboncoin-spark-android/spark-com-adevinta-spark-components-icons-iconbutton-5a530bd4-iconbutton.md) |
| 0.45 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.45 | 1 | [NzSider](ng-zorro-antd-nzsider.md) |
| 0.45 | 1 | [NzListItemAction](ng-zorro-antd-nzlistitemaction.md) |
| 0.45 | 2 | [RadioButton](../leboncoin-spark-android/spark-radiobutton.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-radiobutton-822ca68f-standalone.md) |
| 0.46 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.46 | 2 | [Checkbox](../leboncoin-spark-android/spark-checkbox.md), [Standalone · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-toggles-checkbox-ca6703a5-standalone.md) |
| 0.46 | 1 | [ActionButton · antd](../ant-design-ant-design/antd-actionbutton.md) |
| 0.46 | 1 | [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) |
| 0.46 | 1 | [NzRateItem](ng-zorro-antd-nzrateitem.md) |
| 0.46 | 1 | [NzColorBlock](ng-zorro-antd-nzcolorblock.md) |
| 0.46 | 1 | [Chip](../acme-design-system/fixture-feature-vue-indirection-chip.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/auto-complete/autocomplete-option.component.ts`
- Read on 2026-12-02
- Fingerprint `c33b9a7e5f1a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
