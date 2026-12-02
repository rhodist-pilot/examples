---
component: NG-ZORRO/ng-zorro-antd#components/input/input-otp.component.ts:NzInputOtp
name: NzInputOtp
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@vthinkxie"
ownerSource: codeowners
version: 22.2.1
score: 70.16
dimensions:
  accessibility: 0.5625
  api-design: 0.9333
  code-quality: 0.9
  composition: 0.8
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.6446
  resilience: 0.4
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 19
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - form-field-name
  - import-hygiene
  - input-documentation
  - labels-from-page
  - light-dependencies
  - loading-state-handling
  - pluralization
  - small-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/radio/radio-group.component.ts:NzRadioGroup
  - NG-ZORRO/ng-zorro-antd#components/layout/sider-trigger.component.ts:NzSiderTrigger
  - radix-ui/primitives#packages/react/password-toggle-field/src/password-toggle-field.tsx:PasswordToggleFieldInput
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-drop-indicator.component.ts:NzTreeDropIndicator
  - NG-ZORRO/ng-zorro-antd#components/upload/upload-btn.component.ts:NzUploadBtn
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d14425126520
---

# NzInputOtp

[← all components](../../README.md) · 70.2 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@vthinkxie](https://github.com/vthinkxie) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzInputOtp
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzInputOtp"]{0.563, 1.000, 0.933, 0.000, 0.831, 0.645, 0.900, 1.000, 0.000, 0.400, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 5 | 56%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 93% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 2 of 5 | 64% |
| Code Quality | 0.08 | 70% | 6 of 7 | 90% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 1 of 4 | 40%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzLength, nzSize, disabled, nzStatus, nzFormatter, nzMask. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put the attributes the page passes on the element that carries the component's role, or accept aria-label, aria-labelledby and aria-describedby as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Bundle size | Performance | 40% | The component's built code stays within the organization's budget for its category. | Raw bundle is 67560 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Dependency weight | Performance | 54% | The component delivers little code from outside its own repository. | The component delivers 84.8 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/input/input-otp.component.ts:200` | `unicorn/no-new-array` | error | Do not use `new Array(singleArgument)`. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-input-otp
└─ input      onFocus onKeydown
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **nz-input-otp** — Rhodist could not tell what kind of element \<nz-input-otp> is.
- (!) **input** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzInputOtp
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzInputOtp: [0.93, 0.50] radius: 8, color: #1a7f37
    NzRadioGroup: [0.82, 0.60]
    NzSiderTrigger: [0.37, 0.65]
    PasswordToggleFieldInput: [0.27, 0.52]
    NzTreeDropIndicator: [0.20, 0.68]
    NzUploadBtn: [0.16, 0.25]
    RootCmp: [0.09, 0.15]
    Searchbar: [0.09, 0.38]
    NzTextareaCount: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.31 | 1 | [NzRadioGroup](ng-zorro-antd-nzradiogroup.md) |
| 0.33 | 1 | [NzSiderTrigger](ng-zorro-antd-nzsidertrigger.md) |
| 0.33 | 1 | [PasswordToggleFieldInput](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldinput.md) |
| 0.34 | 1 | [NzTreeDropIndicator](ng-zorro-antd-nztreedropindicator.md) |
| 0.34 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.34 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.34 | 1 | [Searchbar](ng-zorro-antd-searchbar.md) |
| 0.34 | 1 | [NzTextareaCount](ng-zorro-antd-nztextareacount.md) |
| 0.34 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.35 | 1 | [DropdownOption](../tusen-ai-naive-ui/naive-ui-dropdownoption.md) |
| 0.35 | 1 | [UploadProgress](../tusen-ai-naive-ui/naive-ui-uploadprogress.md) |
| 0.35 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.35 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |
| 0.35 | 1 | [DropdownGroup](../tusen-ai-naive-ui/naive-ui-dropdowngroup.md) |
| 0.35 | 1 | [NzFormItemFeedbackIcon](ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.35 | 1 | [NotificationProvider](../tusen-ai-naive-ui/naive-ui-notificationprovider.md) |
| 0.35 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.35 | 1 | [Time](../tusen-ai-naive-ui/naive-ui-time.md) |
| 0.35 | 1 | [NzTreeNodeIndents](ng-zorro-antd-nztreenodeindents.md) |
| 0.35 | 1 | [TooltipTrigger](../radix-ui-primitives/radix-ui-react-tooltip-tooltiptrigger.md) |
| 0.35 | 1 | [NDialogEnvironment](../tusen-ai-naive-ui/naive-ui-ndialogenvironment.md) |
| 0.35 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.36 | 1 | [FormLabel](../radix-ui-primitives/radix-ui-react-form-formlabel.md) |
| 0.36 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.36 | 1 | [NzResizeHandles](ng-zorro-antd-nzresizehandles.md) |
| 0.36 | 1 | [RadioGroupItemTrigger](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitemtrigger.md) |
| 0.36 | 1 | [FilterButton](../tusen-ai-naive-ui/naive-ui-filterbutton.md) |
| 0.36 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.36 | 1 | [FormMessage](../radix-ui-primitives/radix-ui-react-form-formmessage.md) |
| 0.36 | 1 | [SelectionMenu](../tusen-ai-naive-ui/naive-ui-selectionmenu.md) |
| 0.36 | 1 | [WebAwesomeFormAssociatedElement](../shoelace-style-webawesome/awesome-me-webawesome-webawesomeformassociatedelement.md) |
| 0.36 | 1 | [LoadingBarProvider](../tusen-ai-naive-ui/naive-ui-loadingbarprovider.md) |
| 0.36 | 1 | [TsConfigProvider](../tusen-ai-naive-ui/naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.36 | 1 | [NzListItemExtra](ng-zorro-antd-nzlistitemextra.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/input/input-otp.component.ts`
- Read on 2026-12-02
- Fingerprint `d14425126520`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
