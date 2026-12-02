---
component: NG-ZORRO/ng-zorro-antd#components/modal/modal-container.component.ts:NzModalContainer
name: NzModalContainer
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@hsuanxyz"
ownerSource: codeowners
version: 22.2.1
score: 74.64
dimensions:
  accessibility: 0.6667
  api-design: 1
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.2888
  resilience: null
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: 1
findings: 16
failing:
  - button-name
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - focus-management
  - import-hygiene
  - light-dependencies
  - semantic-elements
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - sveltejs/kit#tests/src/tests/dialog/dialog-shadow-field-test.svelte:DialogShadowFieldTest
  - tusen-ai/naive-ui#src/carousel/src/CarouselArrow.tsx:CarouselArrow
  - tailwindlabs/headlessui#playgrounds/vue/src/components/Button.vue:Button
  - sveltejs/kit#tests/src/tests/tooltip/tooltip-scroll-container-test.svelte:TooltipScrollContainerTest
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-close.component.ts:NzModalClose
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: aa72789170eb
---

# NzModalContainer

[← all components](../../README.md) · 74.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@hsuanxyz](https://github.com/hsuanxyz) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzModalContainer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzModalContainer"]{0.667, 1.000, 1.000, 0.000, 0.769, 0.289, 0.938, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 8 | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 1 of 5 | 29%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Button names | Accessibility | 0% | Every button has a name assistive technology can announce. | Give every button a name assistive technology can announce: visible text, a labeling attribute, or a labeling relationship. An icon-only button needs a label of its own. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Focus management | Accessibility | 0% | A component that shows and hides content moves focus into it when it opens, keeps focus inside while it is open, and returns focus when it closes. | Move focus into the overlay when it opens, contain focus while it is open, and return focus to the triggering element when it closes. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 160455 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Dependency weight | Performance | 21% | The component delivers little code from outside its own repository. | The component delivers 371.4 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Compressed bundle size | Performance | 24% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 25859 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Semantic elements | Accessibility | 33% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

8 elements, nested 5 deep: 2 interactive, 4 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
nz-modal-container  role="dialog"
└─ div              role="document"
   └─ div
      ├─ button     when config.nzClosable is true
      ├─ div        when config.nzTitle is true
      ├─ div
      │  └─ div     when isStringContent is true
      └─ div        when config.nzFooter is provided
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **nz-modal-container** — Interactive, with no accessible name.
- (!) **nz-modal-container** — Responds to pointer input but not to the keyboard.
- (!) **button** — Interactive, with no accessible name.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzModalContainer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzModalContainer: [0.93, 0.50] radius: 8, color: #1a7f37
    DialogShadowFieldTest: [0.82, 0.48]
    CarouselArrow: [0.55, 0.20]
    Button · playground-vue: [0.48, 0.45]
    TooltipScrollContainerTest: [0.44, 0.46]
    NzModalClose: [0.40, 0.76]
    CopyCodeButton: [0.23, 0.10]
    NDialog: [0.18, 0.22]
    FocusTrap: [0.08, 0.30]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.32 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.33 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.34 | 1 | [Button · playground-vue](../tailwindlabs-headlessui/playground-vue-button.md) |
| 0.34 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.34 | 1 | [NzModalClose](ng-zorro-antd-nzmodalclose.md) |
| 0.35 | 1 | [CopyCodeButton](../huntabyte-bits-ui/docs-copycodebutton.md) |
| 0.35 | 1 | [NDialog](../tusen-ai-naive-ui/naive-ui-ndialog.md) |
| 0.36 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.36 | 1 | [SliderHandleUIControlDeprecated](../leboncoin-spark-ios/spark-sliderhandleuicontroldeprecated.md) |
| 0.36 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.36 | 1 | [MicroAnimationContentUIView](../leboncoin-spark-ios/spark-microanimationcontentuiview.md) |
| 0.36 | 1 | [Button · playground-react](../tailwindlabs-headlessui/playground-react-button.md) |
| 0.36 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.36 | 1 | [NzModalConfirmContainer](ng-zorro-antd-nzmodalconfirmcontainer.md) |
| 0.37 | 1 | [MenuFilterPopup](../mui-base-ui/base-ui-react-menufilterpopup.md) |
| 0.37 | 1 | [FocusScopeScrollTest](../sveltejs-kit/tests-focusscopescrolltest.md) |
| 0.37 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.37 | 1 | [PasswordToggleFieldToggle](../radix-ui-primitives/radix-ui-react-password-toggle-field-passwordtogglefieldtoggle.md) |
| 0.37 | 1 | [AddButton](../react-component-tabs/rc-component-tabs-addbutton.md) |
| 0.37 | 1 | [SwitchTest](../sveltejs-kit/tests-switchtest.md) |
| 0.37 | 1 | [TooltipForceMountTest](../sveltejs-kit/tests-tooltipforcemounttest.md) |
| 0.37 | 1 | [TooltipDemoCustom](../huntabyte-bits-ui/docs-tooltipdemocustom.md) |
| 0.37 | 1 | [LinkPreviewForceMountTest](../sveltejs-kit/tests-linkpreviewforcemounttest.md) |
| 0.37 | 2 | [ComboboxTriggerInputTest](../sveltejs-kit/tests-comboboxtriggerinputtest.md), [SelectChildTriggerTest](../sveltejs-kit/tests-selectchildtriggertest.md) |
| 0.37 | 1 | [SparkUIRadioButton](../leboncoin-spark-ios/spark-sparkuiradiobutton.md) |
| 0.37 | 1 | [PortalDemo](../huntabyte-bits-ui/docs-portaldemo.md) |
| 0.37 | 1 | [AvatarTest](../sveltejs-kit/tests-avatartest.md) |
| 0.38 | 1 | [TextFieldAddonsUIView](../leboncoin-spark-ios/spark-textfieldaddonsuiview.md) |
| 0.38 | 1 | [TooltipTriggerTeardownTest](../sveltejs-kit/tests-tooltiptriggerteardowntest.md) |
| 0.38 | 1 | [LinkPreviewTest](../sveltejs-kit/tests-linkpreviewtest.md) |
| 0.38 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accessible-icon-page-page.md) |
| 0.38 | 5 | [DateHeader](ng-zorro-antd-dateheader.md), [DecadeHeader](ng-zorro-antd-decadeheader.md), [MonthHeader](ng-zorro-antd-monthheader.md), [QuarterHeader](ng-zorro-antd-quarterheader.md), [YearHeader](ng-zorro-antd-yearheader.md) |
| 0.38 | 1 | [DialogShadowRootTest](../sveltejs-kit/tests-dialogshadowroottest.md) |
| 0.38 | 2 | [MeterTest](../sveltejs-kit/tests-metertest.md), [ProgressTest](../sveltejs-kit/tests-progresstest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 5. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/modal/modal-container.component.ts`
- Read on 2026-12-02
- Fingerprint `aa72789170eb`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
