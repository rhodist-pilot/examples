---
component: NG-ZORRO/ng-zorro-antd#components/affix/affix.component.ts:NzAffix
name: NzAffix
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@cipchk"
ownerSource: codeowners
version: 22.2.1
score: 65.26
dimensions:
  accessibility: null
  api-design: 0.8333
  code-quality: 0.8906
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.7917
  resilience: 0.125
  security: 1
  testing: 0.3077
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - interaction-tests
  - loading-state-handling
  - null-tolerance
  - ssr-compatibility
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - shoelace-style/webawesome#packages/webawesome/src/components/markdown/markdown.ts:WaMarkdown
  - vuejs/test-utils#dist/vue-test-utils.esm-bundler.mjs:RouterLinkStub
  - vuejs/test-utils#dist/vue-test-utils.esm-bundler.mjs:RouterLinkStub
  - NG-ZORRO/ng-zorro-antd#components/modal/modal-title.component.ts:NzModalTitle
  - angular/components#fesm2022/stepper.mjs:CdkStep
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f3a043b59b4f
---

# NzAffix

[← all components](../../README.md) · 65.3 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@cipchk](https://github.com/cipchk) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzAffix
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NzAffix"]{1.000, 0.833, 0.000, 0.308, 0.792, 0.891, 1.000, 0.125, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 83% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 1 of 5 | 31%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 79% |
| Code Quality | 0.08 | 70% | 6 of 7 | 89% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 13%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: nzTarget, nzOffsetTop, nzOffsetBottom, onNzChange. |
| Interaction tests | Testing | 0% | The component's tests drive it the way a person would, in at least `requiredCount` tests. | Add tests that simulate real user interactions — clicks, typing, keyboard navigation — rather than only asserting on rendered output. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 3 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 9 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ ng-content  slot: default
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzAffix
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzAffix: [0.93, 0.50] radius: 8, color: #1a7f37
    WaMarkdown: [0.82, 0.71]
    RouterLinkStub · vue/test-utils +1 tied: [0.37, 0.42]
    NzModalTitle: [0.22, 0.75]
    CdkStep: [0.19, 0.36]
    WaResizeObserver: [0.12, 0.72]
    NzOption: [0.11, 0.62]
    Tabs: [0.11, 0.90]
    Timeline: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 1 | [WaMarkdown](../shoelace-style-webawesome/awesome-me-webawesome-wamarkdown.md) |
| 0.28 | 2 | [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md), [RouterLinkStub · @vue/test-utils](../vuejs-test-utils/vue-test-utils-routerlinkstub.md) |
| 0.29 | 1 | [NzModalTitle](ng-zorro-antd-nzmodaltitle.md) |
| 0.29 | 1 | [CdkStep](../angular-components/angular-cdk-cdkstep.md) |
| 0.29 | 1 | [WaResizeObserver](../shoelace-style-webawesome/awesome-me-webawesome-waresizeobserver.md) |
| 0.29 | 1 | [NzOption](ng-zorro-antd-nzoption.md) |
| 0.29 | 1 | [Tabs](../acme-design-system/fixture-feature-vue-compound-tabs.md) |
| 0.30 | 1 | [Timeline](../tusen-ai-naive-ui/naive-ui-timeline.md) |
| 0.30 | 1 | [UploadTrigger](../tusen-ai-naive-ui/naive-ui-uploadtrigger.md) |
| 0.30 | 1 | [NzListItemMetaDescription](ng-zorro-antd-nzlistitemmetadescription.md) |
| 0.31 | 1 | [NzDropdownMenu](ng-zorro-antd-nzdropdownmenu.md) |
| 0.31 | 1 | [InputGroupLabel](../tusen-ai-naive-ui/naive-ui-inputgrouplabel.md) |
| 0.31 | 1 | [NzAutocompleteOptgroup](ng-zorro-antd-nzautocompleteoptgroup.md) |
| 0.31 | 4 | [A](../tusen-ai-naive-ui/naive-ui-a.md), [InputGroup](../tusen-ai-naive-ui/naive-ui-inputgroup.md), [LayoutHeader](../tusen-ai-naive-ui/naive-ui-layoutheader.md), [UploadDragger](../tusen-ai-naive-ui/naive-ui-uploaddragger.md) |
| 0.31 | 1 | [NIconWrapper](../tusen-ai-naive-ui/naive-ui-niconwrapper.md) |
| 0.31 | 1 | [Steps](../huntabyte-bits-ui/docs-steps.md) |
| 0.31 | 1 | [NzTooltip](ng-zorro-antd-nztooltip.md) |
| 0.32 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.32 | 1 | [AlertDescription](../huntabyte-bits-ui/docs-alertdescription.md) |
| 0.32 | 1 | [NzSliderTrack](ng-zorro-antd-nzslidertrack.md) |
| 0.32 | 1 | [MessageProvider](../tusen-ai-naive-ui/naive-ui-messageprovider.md) |
| 0.32 | 1 | [LayoutFooter](../tusen-ai-naive-ui/naive-ui-layoutfooter.md) |
| 0.32 | 2 | [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md), [FloatingOverlay · @floating-ui/react](../floating-ui-floating-ui/floating-ui-react-floatingoverlay.md) |
| 0.32 | 1 | [Affix](../tusen-ai-naive-ui/naive-ui-affix.md) |
| 0.32 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.32 | 1 | [TabPane](../tusen-ai-naive-ui/naive-ui-tabpane.md) |
| 0.32 | 1 | [NzGraphNode](ng-zorro-antd-nzgraphnode.md) |
| 0.32 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.32 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.32 | 1 | [NzListItemMetaAvatar](ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.32 | 1 | [TreeNode](../tusen-ai-naive-ui/naive-ui-treenode.md) |
| 0.32 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.33 | 1 | [Portal](../radix-ui-primitives/radix-ui-react-portal-portal.md) |
| 0.33 | 1 | [NzResizeHandle](ng-zorro-antd-nzresizehandle.md) |
| 0.33 | 1 | [CascaderOption](../tusen-ai-naive-ui/naive-ui-cascaderoption.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/affix/affix.component.ts`
- Read on 2026-12-02
- Fingerprint `f3a043b59b4f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
