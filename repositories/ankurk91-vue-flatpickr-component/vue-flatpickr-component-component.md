---
component: ankurk91/vue-flatpickr-component#src/component.js:Component
name: Component
repository: ankurk91/vue-flatpickr-component
origin: installed
owner: ankurk91
ownerSource: manifest
version: 9.0.8
score: 64.66
dimensions:
  accessibility: 0.6923
  api-design: 0.75
  code-quality: 1
  composition: 0.6
  dependencies: 1
  documentation: 0.5
  i18n: 0
  performance: 0.6667
  resilience: 0.5
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - form-field-name
  - form-integration
  - input-documentation
  - loading-state-handling
  - pluralization
  - test-existence
  - tree-shakability
similar:
  - tailwindlabs/headlessui#playgrounds/react/components/input.tsx:Input
  - umijs/dumi#theme-default/slots/SearchBar/Input.js:Input
  - ant-design/ant-design#components/rate/index.tsx:Rate
  - leboncoin/spark-ios#Modules/Components/TextInput/Sources/Core/TextField/View/UIKit/TextFieldUIView.swift:TextFieldUIView
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadItemDeleteTrigger.tsx:FileUpload.ItemDeleteTrigger
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: c725c3008db5
---

# Component

[← all components](../../README.md) · 64.7 · vue · ankurk91/vue-flatpickr-component

**Author:** `ankurk91` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Component
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Security"]
  curve c["Component"]{0.692, 1.000, 0.750, 0.500, 0.000, 0.667, 1.000, 1.000, 0.000, 0.500, 0.600, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 · 1 could not be checked | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 75% |
| Documentation | 0.10 | 70% | 4 of 7 | 50%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 2 of 5 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 4 | 60% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Controlled and uncontrolled state | API Design | 0% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Form field names | Accessibility | 0% | Every form field has a name assistive technology can announce. | Give every form field a name assistive technology can announce, usually a label tied to the field. Placeholder text is not a name. |
| Form integration | Composition & Integration | 0% | A form control takes part in a form the way the platform's own controls do. | Support standard form patterns — a name, a value, and a change handler — so the component works inside existing form infrastructure. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: modelValue, config, events, disabled. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 48% | The component delivers 108.2 KB of code from outside its repository, most of it from flatpickr. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/component.js:212` | `no-unused-expressions` | error | Expected expression to be used |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
input
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **input** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Component
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Component: [0.93, 0.50] radius: 8, color: #1a7f37
    Input · playground-react: [0.82, 0.22]
    Input · dumi: [0.40, 0.57]
    Rate: [0.26, 0.55]
    TextFieldUIView: [0.24, 0.70]
    FileUpload.ItemDeleteTrigger +1 tied: [0.24, 0.79]
    HiddenInput: [0.24, 0.57]
    TextEditorUIView: [0.19, 0.90]
    NzResizeHandles: [0.08, 0.64]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [Input · playground-react](../tailwindlabs-headlessui/playground-react-input.md) |
| 0.33 | 1 | [Input · dumi](../umijs-dumi/dumi-input.md) |
| 0.34 | 1 | [Rate](../ant-design-ant-design/antd-rate.md) |
| 0.35 | 1 | [TextFieldUIView](../leboncoin-spark-ios/spark-textfielduiview.md) |
| 0.35 | 2 | [FileUpload.ItemDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](../leboncoin-spark-web/spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.35 | 1 | [HiddenInput](../huntabyte-bits-ui/bits-ui-hiddeninput.md) |
| 0.35 | 1 | [TextEditorUIView](../leboncoin-spark-ios/spark-texteditoruiview.md) |
| 0.36 | 1 | [NzResizeHandles](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandles.md) |
| 0.36 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.37 | 1 | [NzTreeNodeIndents](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodeindents.md) |
| 0.37 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.37 | 1 | [RatingGroupDemoCustom](../huntabyte-bits-ui/docs-ratinggroupdemocustom.md) |
| 0.37 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.37 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.37 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.37 | 1 | [NzInputOtp](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzinputotp.md) |
| 0.37 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.37 | 2 | [DatePickerSpreadPropsTest](../sveltejs-kit/tests-datepickerspreadpropstest.md), [TimeFieldSpreadPropsTest](../sveltejs-kit/tests-timefieldspreadpropstest.md) |
| 0.38 | 3 | [DateRangeFieldSpreadPropsTest](../sveltejs-kit/tests-daterangefieldspreadpropstest.md), [DateRangePickerSpreadPropsTest](../sveltejs-kit/tests-daterangepickerspreadpropstest.md), [TimeRangeFieldSpreadPropsTest](../sveltejs-kit/tests-timerangefieldspreadpropstest.md) |
| 0.38 | 1 | [ButtonStaticScenario](../leboncoin-spark-android/spark-catalog-buttonstaticscenario.md) |
| 0.38 | 1 | [Button](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.38 | 1 | [IconButtonBellShakeScenario](../leboncoin-spark-android/spark-catalog-iconbuttonbellshakescenario.md) |
| 0.38 | 1 | [ComponentAnatomy](../shoelace-style-webawesome/awesome-me-webawesome-componentanatomy.md) |
| 0.38 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.38 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.38 | 2 | [AccordionMultiTest](../sveltejs-kit/tests-accordionmultitest.md), [AccordionSingleTest](../sveltejs-kit/tests-accordionsingletest.md) |
| 0.38 | 1 | [NzListItemAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) |
| 0.38 | 2 | [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-index-codemirror.md), [CodeMirror · @codesandbox/sandpack-react](../codesandbox-sandpack/codesandbox-sandpack-react-dist-unstyled-index-codemirror.md) |
| 0.38 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.38 | 1 | [Equation](../tusen-ai-naive-ui/naive-ui-equation.md) |
| 0.39 | 1 | [TableColumnResizer](../leboncoin-spark-web/spark-ui-components-tablecolumnresizer.md) |
| 0.39 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.39 | 1 | [Textarea](../leboncoin-spark-web/spark-ui-components-textarea.md) |
| 0.39 | 1 | [ConfiguratorComponentsScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentsscreen.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/component.js`
- Read on 2026-12-02
- Fingerprint `c725c3008db5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
