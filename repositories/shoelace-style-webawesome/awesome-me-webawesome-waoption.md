---
component: shoelace-style/webawesome#packages/webawesome/src/components/option/option.ts:WaOption
name: WaOption
repository: shoelace-style/webawesome
origin: written
owner: Web Awesome
ownerSource: manifest
version: 3.15.0
score: 71.81
dimensions:
  accessibility: 0.8571
  api-design: 0.8571
  code-quality: 0.9167
  composition: 1
  dependencies: 0.5
  documentation: 0.2143
  i18n: null
  performance: 0.1667
  resilience: 0.5
  security: 1
  testing: 0.6
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - interaction-tests
  - loading-state-handling
  - no-known-vulnerabilities
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/breadcrumb/breadcrumb.ts:WaBreadcrumb
  - shoelace-style/webawesome#packages/webawesome/src/components/tab/tab.ts:WaTab
  - shoelace-style/webawesome#packages/webawesome/src/components/lightbox-item/lightbox-item.ts:WaLightboxItem
  - NG-ZORRO/ng-zorro-antd#components/segmented/segmented-item.component.ts:NzSegmentedItem
  - tusen-ai/naive-ui#src/carousel/src/CarouselItem.tsx:CarouselItem
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: ee239935d26d
---

# WaOption

[← all components](../../README.md) · 71.8 · lit · shoelace-style/webawesome

**Author:** `Web Awesome` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title WaOption
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["WaOption"]{0.857, 1.000, 0.857, 0.214, 0.600, 0.167, 0.917, 0.500, 0.500, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 6 of 7 | 86% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 86% |
| Documentation | 0.10 | 70% | 1 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 60% |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 3 | 50% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Expand the component description to at least 20 words — describe its purpose, primary use cases and key behaviors, not just its name. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 14 runtime dependencies against a threshold of 3. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: nanoid 5.1.5 (high, GHSA-28wg-ghj8-5hjv, fixed in 5.1.16); nanoid 5.1.5 (high, GHSA-2v37-7h3g-55p8, fixed in 5.1.6); nanoid 5.1.5 (high, GHSA-xwg4-73v4-xw9w, fixed in 5.1.11). |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 0% | Raw bundle is 139334 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 10% | Gzipped bundle is 28718 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 2 deep: 1 interactive, 2 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
wa-option   role="option"  ·  aria-selected="(dynamic)"  ·  aria-disabled="(dynamic)"
├─ wa-icon  when selected is true  ·  aria-hidden="true"
├─ span     when selected is false  ·  aria-hidden="true"
├─ slot     slot: start
├─ slot     slot: default
└─ slot     slot: end
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **wa-option** — Responds to pointer input but not to the keyboard.
- (~) **wa-icon** — Rhodist could not tell what kind of element \<wa-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title WaOption
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    WaOption: [0.93, 0.50] radius: 8, color: #1a7f37
    WaBreadcrumb: [0.82, 0.54]
    WaTab: [0.63, 0.69]
    WaLightboxItem: [0.37, 0.68]
    NzSegmentedItem: [0.28, 0.32]
    CarouselItem: [0.27, 0.40]
    WaTabPanel: [0.26, 0.63]
    NzMenuItem: [0.11, 0.23]
    NzAlertMarquee: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.38 | 1 | [WaBreadcrumb](awesome-me-webawesome-wabreadcrumb.md) |
| 0.40 | 1 | [WaTab](awesome-me-webawesome-watab.md) |
| 0.41 | 1 | [WaLightboxItem](awesome-me-webawesome-walightboxitem.md) |
| 0.42 | 1 | [NzSegmentedItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsegmenteditem.md) |
| 0.42 | 1 | [CarouselItem](../tusen-ai-naive-ui/naive-ui-carouselitem.md) |
| 0.42 | 1 | [WaTabPanel](awesome-me-webawesome-watabpanel.md) |
| 0.43 | 1 | [NzMenuItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenuitem.md) |
| 0.44 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.44 | 1 | [WaTree](awesome-me-webawesome-watree.md) |
| 0.44 | 1 | [WaCheckboxGroup](awesome-me-webawesome-wacheckboxgroup.md) |
| 0.45 | 1 | [WaTimelineItem](awesome-me-webawesome-watimelineitem.md) |
| 0.45 | 1 | [GithubButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-githubbutton.md) |
| 0.45 | 1 | [NzFormControl](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformcontrol.md) |
| 0.45 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.45 | 1 | [WaStep](awesome-me-webawesome-wastep.md) |
| 0.46 | 1 | [FocusScope](../adobe-react-spectrum/react-aria-focus-focusscope.md) |
| 0.46 | 1 | [Arrow](../huntabyte-bits-ui/bits-ui-arrow.md) |
| 0.46 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.46 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.46 | 1 | [Tab](../tusen-ai-naive-ui/naive-ui-tab.md) |
| 0.46 | 1 | [NzUploadBtn](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzuploadbtn.md) |
| 0.46 | 1 | [AjaxUploader](../react-component-upload/rc-component-upload-ajaxuploader.md) |
| 0.46 | 1 | [ListboxOption](../tailwindlabs-headlessui/headlessui-vue-listboxoption.md) |
| 0.46 | 1 | [CdkTable](../angular-components/angular-cdk-cdktable.md) |
| 0.46 | 1 | [WaProgressBar](awesome-me-webawesome-waprogressbar.md) |
| 0.46 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.46 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.46 | 1 | [WaBreadcrumbItem](awesome-me-webawesome-wabreadcrumbitem.md) |
| 0.46 | 1 | [Select.Placeholder](../leboncoin-spark-web/spark-ui-components-select-placeholder.md) |
| 0.46 | 1 | [VisuallyHidden](../huntabyte-bits-ui/bits-ui-visuallyhidden.md) |
| 0.46 | 1 | [ComboboxOption](../tailwindlabs-headlessui/headlessui-vue-comboboxoption.md) |
| 0.46 | 1 | [Loading](../tusen-ai-naive-ui/naive-ui-loading.md) |
| 0.46 | 1 | [NzRibbon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzribbon.md) |
| 0.47 | 1 | [NzSpin](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzspin.md) |
| 0.47 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.47 | 1 | [NzCollapsePanel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcollapsepanel.md) |
| 0.47 | 1 | [DialogDemoCustom](../huntabyte-bits-ui/docs-dialogdemocustom.md) |
| 0.47 | 1 | [BreadcrumbItem](../tusen-ai-naive-ui/naive-ui-breadcrumbitem.md) |
| 0.47 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.47 | 1 | [NzButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbutton.md) |

## Where these numbers came from

- Source: `packages/webawesome/src/components/option/option.ts`
- Read on 2026-12-02
- Fingerprint `ee239935d26d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
