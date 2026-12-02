---
component: leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListNextButton.tsx:ScrollingList.NextButton
name: ScrollingList.NextButton
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 18.3.0
score: 70.88
dimensions:
  accessibility: 0.75
  api-design: 0.4
  code-quality: 0.9474
  composition: 0.75
  dependencies: 0.6354
  documentation: 0.5625
  i18n: null
  performance: 0.6864
  resilience: 0.5
  security: 1
  testing: 0.5385
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - input-documentation
  - interaction-tests
  - keyboard-operability
  - peer-dependency-correctness
  - small-dependency-tree
  - tree-shakability
  - typed-inputs
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#packages/components/src/scrolling-list/ScrollingListPrevButton.tsx:ScrollingList.PrevButton
  - ant-design/x#es/sender/components/ActionButton.js:ActionButton
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadItemDeleteTrigger.tsx:FileUpload.ItemDeleteTrigger
  - leboncoin/spark-web#packages/components/src/file-upload/FileUploadRejectedFileDeleteTrigger.tsx:FileUpload.RejectedFileDeleteTrigger
  - ant-design/ant-design#components/steps/index.tsx:Steps
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e4de978cc465
---

# ScrollingList.NextButton

[← all components](../../README.md) · 70.9 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ScrollingList.NextButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["ScrollingList.NextButton"]{0.750, 1.000, 0.400, 0.563, 0.538, 0.686, 0.947, 0.635, 0.500, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 40%, below threshold |
| Documentation | 0.10 | 70% | 5 of 7 | 56%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 54%, below threshold |
| Performance | 0.05 | 60% | 2 of 4 · 1 could not be checked | 69% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 3 · 2 could not be checked | 64%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 50% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: aria-label, onClick. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: aria-label, onClick. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Peer dependencies | Dependencies | 25% | Every peer dependency's declared range accepts the version the organization installs. | Fix the peer dependency ranges that do not match the versions the org installs: react, react-dom, tailwindcss. |
| Dependency tree size | Dependencies | 29% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 115 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
IconButton                aria-label="(dynamic)"  ·  aria-controls="scrolling-list-items"
└─ Icon
   └─ ArrowVerticalRight
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **IconButton** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [ArrowVerticalRight](spark-ui-icons-arrowverticalright.md) | `@spark-ui/icons/ArrowVerticalRight` | 61.9 |
| [Icon](spark-ui-components-icon.md) | `../icon` | 79.0 |
| [IconButton](spark-ui-components-iconbutton.md) | `../icon-button` | 72.2 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ScrollingList.NextButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollingList.NextButton +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    ActionButton: [0.82, 0.14]
    FileUpload.ItemDeleteTrigger +1 tied: [0.63, 0.71]
    Steps: [0.19, 0.35]
    Icon · ant-design/icons +1 tied: [0.18, 0.20]
    PickerButton: [0.14, 0.46]
    PanelPresets: [0.13, 0.10]
    NzSelectClear: [0.09, 0.43]
    Carousel.NextButton +1 tied: [0.08, 0.49]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [ScrollingList.PrevButton](spark-ui-components-scrollinglist-prevbutton.md) |
| 0.15 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.18 | 2 | [FileUpload.ItemDeleteTrigger](spark-ui-components-fileupload-itemdeletetrigger.md), [FileUpload.RejectedFileDeleteTrigger](spark-ui-components-fileupload-rejectedfiledeletetrigger.md) |
| 0.24 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.25 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.25 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.25 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.26 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.26 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.26 | 1 | [TextArea](../ant-design-x/ant-design-x-textarea.md) |
| 0.26 | 1 | [MenuItem](../radix-ui-primitives/radix-ui-react-menu-menuitem.md) |
| 0.27 | 1 | [Close](../tusen-ai-naive-ui/naive-ui-close.md) |
| 0.27 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.27 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tour-purepanel-purepanel.md) |
| 0.28 | 1 | [AccordionTrigger](../radix-ui-primitives/radix-ui-react-accordion-accordiontrigger.md) |
| 0.28 | 1 | [Menu.Separator](spark-ui-components-menu-separator.md) |
| 0.28 | 1 | [Progress.Track](spark-ui-components-progress-track.md) |
| 0.28 | 1 | [InternalMenu](../ant-design-ant-design/antd-internalmenu.md) |
| 0.28 | 1 | [CheckboxLabel](spark-ui-components-checkboxlabel.md) |
| 0.28 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.28 | 5 | [AlertDialog.Portal](spark-ui-components-alertdialog-portal.md), [Dialog.Portal](spark-ui-components-dialog-portal.md), [Drawer.Portal](spark-ui-components-drawer-portal.md), [InputGroup.LeadingIcon](spark-ui-components-inputgroup-leadingicon.md), [InputGroup.TrailingIcon](spark-ui-components-inputgroup-trailingicon.md) |
| 0.28 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.28 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.29 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.29 | 1 | [FormControl](../radix-ui-primitives/radix-ui-react-form-formcontrol.md) |
| 0.29 | 1 | [NzEmptySimple](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzemptysimple.md) |
| 0.29 | 1 | [ScrollingList.SkipButton](spark-ui-components-scrollinglist-skipbutton.md) |
| 0.29 | 1 | [AccordionItem](../radix-ui-primitives/radix-ui-react-accordion-accordionitem.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/components/src/scrolling-list/ScrollingListNextButton.tsx`
- Read on 2026-12-02
- Fingerprint `e4de978cc465`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
