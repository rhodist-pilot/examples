---
component: leboncoin/spark-web#e2e/components/scrolling-list/index.tsx:ScrollingListImplementation
name: ScrollingListImplementation
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 61.14
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9474
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.1
  i18n: null
  performance: 0.1344
  resilience: null
  security: 1
  testing: 0.7
  token-compliance: 1
  versioning: null
findings: 15
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - license-compatibility
  - light-dependencies
  - small-bundle
  - small-compressed-bundle
  - state-coverage
  - style-overrides
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#e2e/components/carousel/index.tsx:CarouselImplementation
  - vercel/next.js#dist/esm/client/components/errors/graceful-degrade-boundary.js:GracefulDegradeBoundary
  - vercel/next.js#dist/esm/client/components/errors/graceful-degrade-boundary.js:GracefulDegradeBoundary
  - leboncoin/spark-web#packages/components/src/textarea/TextareaLeadingIcon.tsx:TextareaGroup.LeadingIcon
  - leboncoin/spark-web#packages/components/src/textarea/TextareaTrailingIcon.tsx:TextareaGroup.TrailingIcon
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 5cffb3bb1e25
---

# ScrollingListImplementation

[← all components](../../README.md) · 61.1 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ScrollingListImplementation
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["ScrollingListImplementation"]{1.000, 0.500, 0.100, 0.700, 0.134, 0.947, 0.297, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 70% |
| Performance | 0.05 | 60% | 0 of 4 | 13%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

4 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 92127 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Compressed bundle size | Performance | 5% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 14817 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 20% | The component delivers little code from outside its own repository. | The component delivers 388.2 KB of code from outside its repository, most of it from react-router, react-snap-carousel, @radix-ui/react-slot. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Component
```

## What it is built on

This component renders no other component.

## Measures the same as

Rhodist measured this component as identical to 3 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [CarouselImplementation](spark-carouselimplementation.md) | identical |
| [GracefulDegradeBoundary](../vercel-next-js/next-gracefuldegradeboundary.md) | identical |
| [GracefulDegradeBoundary](../vercel-next-js/next-gracefuldegradeboundary.md) | identical |

## How it compares

```mermaid
quadrantChart
    title ScrollingListImplementation
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ScrollingListImplementation +3 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    TextareaGroup.LeadingIcon +2 tied: [0.82, 0.90]
    PageLoader +1 tied: [0.69, 0.12]
    Page · repo/ssr-testing +1 tied: [0.58, 0.41]
    DumiDemo: [0.52, 0.31]
    GradientColorBar: [0.29, 0.61]
    ModeWatcherLite: [0.22, 0.68]
    Page · repo/ssr-testing +1 tied: [0.15, 0.41]
    Page · repo/ssr-testing: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 3 | [CarouselImplementation](spark-carouselimplementation.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md), [GracefulDegradeBoundary · next](../vercel-next-js/next-gracefuldegradeboundary.md) |
| 0.02 | 3 | [TextareaGroup.LeadingIcon](spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.02 | 2 | [PageLoader](../tailwindlabs-headlessui/playground-react-pageloader.md), [TableHeaderSelectionCheckbox](spark-ui-components-tableheaderselectioncheckbox.md) |
| 0.03 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.03 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.04 | 1 | [GradientColorBar](../ant-design-ant-design/antd-gradientcolorbar.md) |
| 0.05 | 1 | [ModeWatcherLite](../svecosystem-mode-watcher/mode-watcher-modewatcherlite.md) |
| 0.05 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.05 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.06 | 1 | [Form.Provider](../ant-design-ant-design/antd-form-provider.md) |
| 0.06 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.07 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.08 | 2 | [ComboboxItem](../mui-base-ui/base-ui-react-comboboxitem.md), [SelectContent](../react-component-select/rc-component-select-selectcontent.md) |
| 0.08 | 1 | [NPerformantEllipsis](../tusen-ai-naive-ui/naive-ui-nperformantellipsis.md) |
| 0.08 | 17 | [AccountBookFilled](../ant-design-ant-design-icons/ant-design-icons-accountbookfilled.md), [AccountBookOutlined](../ant-design-ant-design-icons/ant-design-icons-accountbookoutlined.md), [AccountBookTwoTone](../ant-design-ant-design-icons/ant-design-icons-accountbooktwotone.md), [AimOutlined](../ant-design-ant-design-icons/ant-design-icons-aimoutlined.md), [AlertFilled](../ant-design-ant-design-icons/ant-design-icons-alertfilled.md), [AlertOutlined](../ant-design-ant-design-icons/ant-design-icons-alertoutlined.md) and 11 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 17. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/components/scrolling-list/index.tsx`
- Read on 2026-12-02
- Fingerprint `5cffb3bb1e25`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
