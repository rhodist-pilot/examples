---
component: NG-ZORRO/ng-zorro-antd#components/segmented/segmented-item.component.ts:NzSegmentedItem
name: NzSegmentedItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 66.77
dimensions:
  accessibility: 0.6316
  api-design: 0.9
  code-quality: 0.9167
  composition: 0.8
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.5952
  resilience: 0.25
  security: 1
  testing: 0.3385
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - form-field-name
  - form-integration
  - import-hygiene
  - input-defaults
  - input-documentation
  - interaction-tests
  - labels-from-page
  - loading-state-handling
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - tusen-ai/naive-ui#src/radio/src/Radio.tsx:Radio
  - tusen-ai/naive-ui#src/radio/src/RadioButton.tsx:RadioButton
  - NG-ZORRO/ng-zorro-antd#components/radio/radio.component.ts:NzRadio
  - NG-ZORRO/ng-zorro-antd#components/menu/menu-item.component.ts:NzMenuItem
  - NG-ZORRO/ng-zorro-antd#components/anchor/anchor-link.component.ts:NzAnchorLink
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 27883fd2bf5c
---

# NzSegmentedItem

[← all components](../../README.md) · 66.8 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzSegmentedItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzSegmentedItem"]{0.632, 1.000, 0.900, 0.000, 0.339, 0.595, 0.917, 1.000, 0.250, 0.800, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 6 | 63%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 90% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 34%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 60%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 4 of 4 · 1 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 25%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 4 | 80% |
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
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzValue, nzIcon, nzDisabled. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Input defaults | API Design | 50% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 55% | The component delivers 81.1 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 2 interactive, 3 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
label             onKeydown
├─ input
├─ div            aria-selected="(dynamic)"
│  ├─ span        when nzIcon is true
│  │  └─ nz-icon
│  └─ span        when hasLabel is true
└─ ng-content     slot: default  ·  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzSegmentedItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzSegmentedItem: [0.93, 0.50] radius: 8, color: #1a7f37
    Radio · naive-ui: [0.82, 0.46]
    RadioButton: [0.78, 0.51]
    NzRadio: [0.24, 0.58]
    NzMenuItem: [0.23, 0.40]
    NzAnchorLink: [0.15, 0.83]
    App: [0.10, 0.10]
    NzFormLabel: [0.09, 0.45]
    TableSelectionCheckbox: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Radio · naive-ui](../tusen-ai-naive-ui/naive-ui-radio.md) |
| 0.31 | 1 | [RadioButton](../tusen-ai-naive-ui/naive-ui-radiobutton.md) |
| 0.39 | 1 | [NzRadio](ng-zorro-antd-nzradio.md) |
| 0.39 | 1 | [NzMenuItem](ng-zorro-antd-nzmenuitem.md) |
| 0.40 | 1 | [NzAnchorLink](ng-zorro-antd-nzanchorlink.md) |
| 0.41 | 1 | [App](ng-zorro-antd-app.md) |
| 0.41 | 1 | [NzFormLabel](ng-zorro-antd-nzformlabel.md) |
| 0.41 | 1 | [TableSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableselectioncheckbox.md) |
| 0.41 | 1 | [NzSwitch](ng-zorro-antd-nzswitch.md) |
| 0.42 | 1 | [RadioGroupOption](../tailwindlabs-headlessui/headlessui-vue-radiogroupoption.md) |
| 0.42 | 1 | [NzRibbon](ng-zorro-antd-nzribbon.md) |
| 0.42 | 1 | [WaOption](../shoelace-style-webawesome/awesome-me-webawesome-waoption.md) |
| 0.42 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.42 | 1 | [NzUploadBtn](ng-zorro-antd-nzuploadbtn.md) |
| 0.42 | 1 | [UploadFile](../tusen-ai-naive-ui/naive-ui-uploadfile.md) |
| 0.42 | 1 | [NzCollapsePanel](ng-zorro-antd-nzcollapsepanel.md) |
| 0.42 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.42 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.43 | 1 | [ConfiguredRadioButton](../leboncoin-spark-android/spark-catalog-configuredradiobutton.md) |
| 0.43 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.43 | 1 | [NzButton](ng-zorro-antd-nzbutton.md) |
| 0.43 | 1 | [Radio · antd](../ant-design-ant-design/antd-radio.md) |
| 0.43 | 1 | [NzFormControl](ng-zorro-antd-nzformcontrol.md) |
| 0.43 | 2 | [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-sandpackconsole.md), [SandpackConsole · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-sandpackconsole.md) |
| 0.43 | 1 | [FooterItem](ng-zorro-antd-footeritem.md) |
| 0.43 | 1 | [Checkbox](../ant-design-ant-design/antd-checkbox.md) |
| 0.43 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.43 | 1 | [NzSkeletonElementImage](ng-zorro-antd-nzskeletonelementimage.md) |
| 0.43 | 1 | [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) |
| 0.43 | 1 | [NzBreadCrumbItem](ng-zorro-antd-nzbreadcrumbitem.md) |
| 0.43 | 1 | [NavigationMenuTrigger](../mui-base-ui/base-ui-react-navigationmenutrigger.md) |
| 0.43 | 1 | [NzCheckboxGroup](ng-zorro-antd-nzcheckboxgroup.md) |
| 0.43 | 1 | [Chip.ClearButton](../leboncoin-spark-web/spark-ui-components-chip-clearbutton.md) |
| 0.44 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.44 | 1 | [SegmentedControl.Item](../leboncoin-spark-web/spark-ui-components-segmentedcontrol-item.md) |
| 0.44 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.44 | 1 | [NzSpin](ng-zorro-antd-nzspin.md) |
| 0.44 | 1 | [NzMenuGroup](ng-zorro-antd-nzmenugroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/segmented/segmented-item.component.ts`
- Read on 2026-12-02
- Fingerprint `27883fd2bf5c`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
