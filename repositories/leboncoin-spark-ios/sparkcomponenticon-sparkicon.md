---
component: leboncoin/spark-ios#Modules/Components/Icon/Sources/Core/View/SparkIcon.swift:SparkIcon
name: SparkIcon
repository: leboncoin/spark-ios
origin: written
owner: null
ownerSource: null
version: 2.5.0
score: 79.14
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0.7857
  i18n: null
  performance: 1
  resilience: null
  security: 1
  testing: 0.5
  token-compliance: 1
  versioning: 0.25
findings: 9
failing:
  - accessibility-tests
  - composed-content
  - edge-case-coverage
  - element-access
  - input-naming
  - migration-tooling
  - semver-compliance
  - style-overrides
  - usage-examples
similar:
  - leboncoin/spark-ios#Modules/Components/Button/Sources/Core/View/SwiftUI/SparkButtonImage.swift:SparkButtonImage
  - tailwindlabs/headlessui#packages/@headlessui-react/src/internal/portal-force-root.tsx:ForcePortalRoot
  - tailwindlabs/headlessui#playgrounds/react/app/[...slug]/page-loader.tsx:PageLoader
  - leboncoin/spark-web#packages/components/src/table/internal/TableHeaderSelectionCheckbox.tsx:TableHeaderSelectionCheckbox
  - leboncoin/spark-web#e2e/components/carousel/index.tsx:CarouselImplementation
contract: 0.1.0
ir: 0.26.0
rhodist: source-815389b57d6c
fingerprint: cd95630c9210
---

# SparkIcon

[← all components](../../README.md) · 79.1 · swiftui · leboncoin/spark-ios

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SparkIcon
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["SparkIcon"]{1.000, 0.600, 0.786, 0.500, 1.000, 1.000, 1.000, 0.375, 0.250, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 5 of 6 | 79% |
| Testing | 0.12 | 60% | 2 of 4 | 50%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 3 could not be checked | 100% |
| Code Quality | 0.08 | 70% | 6 of 6 · 2 could not be checked | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | 1 of 3 | 25%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input naming | API Design | 0% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: icon (slot). |
| Migration tooling | Versioning & Stability | 0% | A breaking change comes with a tool that migrates a consumer's code. | Provide automated migration tooling — a codemod or transform — so consumers can update mechanically rather than by hand. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: input 'intent' was removed shipped as a minor bump; input 'size' was removed shipped as a minor bump. Breaking changes require a major bump so consumers can update safely. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Lint against the contract's rules.** Rhodist checks every component against the lint rules in the contract, never a repository's own lint setup. That did not happen here: the contract lists no lint rules, the linter could not run, or the component is in Swift or Kotlin, which Rhodist does not lint yet. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
self  accessibilityIdentifier="(dynamic)"  ·  accessibilityHidden="true"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **self** — Rhodist could not tell what kind of element \<self> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title SparkIcon
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SparkIcon: [0.93, 0.50] radius: 8, color: #1a7f37
    SparkButtonImage: [0.82, 0.55]
    ForcePortalRoot: [0.26, 0.36]
    PageLoader +1 tied: [0.13, 0.10]
    CarouselImplementation +3 tied: [0.13, 0.25]
    TextareaGroup.LeadingIcon +2 tied: [0.12, 0.43]
    Page · repo/ssr-testing +1 tied: [0.10, 0.22]
    DumiDemo: [0.09, 0.18]
    GradientColorBar: [0.08, 0.31]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [SparkButtonImage](sparkcomponentbutton-sparkbuttonimage.md) |
| 0.15 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.16 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](../leboncoin-spark-web/spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.16 | 4 | [CarouselImplementation](../leboncoin-spark-web/spark-carouselimplementation.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [ScrollingListImplementation](../leboncoin-spark-web/spark-scrollinglistimplementation.md) |
| 0.16 | 3 | [TextareaGroup.LeadingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](../leboncoin-spark-web/spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.16 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.16 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.16 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.16 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.17 | 1 | [MotionContent](../ant-design-ant-design/antd-motioncontent.md) |
| 0.17 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.17 | 2 | [MenuFilterGroup](../mui-base-ui/base-ui-react-menufiltergroup.md), [MenuFilterRadioGroup](../mui-base-ui/base-ui-react-menufilterradiogroup.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.17 | 2 | [DialogProvider](../leboncoin-spark-web/spark-ui-components-dialogprovider.md), [DrawerProvider](../leboncoin-spark-web/spark-ui-components-drawerprovider.md) |
| 0.17 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.18 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.18 | 1 | [MultipleContent](../react-component-select/rc-component-select-multiplecontent.md) |
| 0.18 | 2 | [ComboboxItem](../mui-base-ui/base-ui-react-comboboxitem.md), [SelectContent](../react-component-select/rc-component-select-selectcontent.md) |
| 0.18 | 1 | [NPerformantEllipsis](../tusen-ai-naive-ui/naive-ui-nperformantellipsis.md) |
| 0.18 | 1 | [MenuItem](../react-component-menu/rc-component-menu-menuitem.md) |
| 0.18 | 7 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 1 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 7. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `Modules/Components/Icon/Sources/Core/View/SparkIcon.swift`
- Read on 2026-12-02
- Fingerprint `cd95630c9210`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
