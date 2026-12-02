---
component: leboncoin/spark-web#e2e/a11y/pages/Skeleton.tsx:A11ySkeleton
name: A11ySkeleton
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.59
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9474
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.3
  i18n: null
  performance: 0.8818
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 11
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - license-compatibility
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/a11y/pages/Spinner.tsx:A11ySpinner
  - leboncoin/spark-web#e2e/a11y/pages/Kbd.tsx:A11yKbd
  - leboncoin/spark-web#e2e/a11y/pages/Switch.tsx:A11ySwitch
  - leboncoin/spark-web#e2e/a11y/pages/Tag.tsx:A11yTag
  - leboncoin/spark-web#e2e/a11y/pages/Badge.tsx:A11yBadge
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c4ce7a2a501e
---

# A11ySkeleton

[← all components](../../README.md) · 57.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11ySkeleton
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Security"]
  curve c["A11ySkeleton"]{1.000, 0.500, 0.300, 0.000, 0.882, 0.947, 0.297, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 5 | 30%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 | 88% |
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
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
└─ Skeleton
   ├─ Skeleton.Rectangle
   └─ div
      ├─ Skeleton.Circle
      └─ Skeleton.Line
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Skeleton | `@spark-ui/components/skeleton` | _not audited_ |
| [Skeleton.Circle](spark-ui-components-skeleton-circle.md) | `@spark-ui/components/skeleton` | 80.7 |
| [Skeleton.Line](spark-ui-components-skeleton-line.md) | `@spark-ui/components/skeleton` | 80.0 |
| [Skeleton.Rectangle](spark-ui-components-skeleton-rectangle.md) | `@spark-ui/components/skeleton` | 78.2 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11ySkeleton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11ySkeleton: [0.93, 0.50] radius: 8, color: #1a7f37
    A11ySpinner: [0.82, 0.50]
    A11yKbd: [0.29, 0.22]
    A11ySwitch: [0.24, 0.68]
    A11yTag: [0.16, 0.21]
    A11yBadge: [0.11, 0.31]
    A11yToast: [0.10, 0.42]
    A11yChip: [0.08, 0.10]
    A11yDivider: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.03 | 1 | [A11ySpinner](spark-a11yspinner.md) |
| 0.13 | 1 | [A11yKbd](spark-a11ykbd.md) |
| 0.14 | 1 | [A11ySwitch](spark-a11yswitch.md) |
| 0.15 | 1 | [A11yTag](spark-a11ytag.md) |
| 0.16 | 1 | [A11yBadge](spark-a11ybadge.md) |
| 0.16 | 1 | [A11yToast](spark-a11ytoast.md) |
| 0.17 | 1 | [A11yChip](spark-a11ychip.md) |
| 0.17 | 1 | [A11yDivider](spark-a11ydivider.md) |
| 0.18 | 1 | [A11yStepper](spark-a11ystepper.md) |
| 0.18 | 1 | [A11yCheckbox](spark-a11ycheckbox.md) |
| 0.19 | 1 | [A11yPagination](spark-a11ypagination.md) |
| 0.20 | 1 | [A11yIcon](spark-a11yicon.md) |
| 0.20 | 1 | [A11yAvatar](spark-a11yavatar.md) |
| 0.21 | 1 | [A11ySlider](spark-a11yslider.md) |
| 0.21 | 1 | [A11yBreadcrumb](spark-a11ybreadcrumb.md) |
| 0.21 | 1 | [A11yRatingDisplay](spark-a11yratingdisplay.md) |
| 0.21 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.22 | 1 | [SiteHeader](../huntabyte-bits-ui/docs-siteheader.md) |
| 0.22 | 1 | [A11yFormField](spark-a11yformfield.md) |
| 0.23 | 1 | [A11yTextarea](spark-a11ytextarea.md) |
| 0.23 | 1 | [A11yButton](spark-a11ybutton.md) |
| 0.23 | 1 | [A11yFileUpload](spark-a11yfileupload.md) |
| 0.23 | 1 | [A11yIconButton](spark-a11yiconbutton.md) |
| 0.23 | 1 | [NavBottom](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navbottom.md) |
| 0.23 | 1 | [PortalDemo](../huntabyte-bits-ui/docs-portaldemo.md) |
| 0.24 | 1 | [A11yLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.24 | 2 | [ContextMenuDemoTransition](../huntabyte-bits-ui/docs-contextmenudemotransition.md), [TooltipDemo](../huntabyte-bits-ui/docs-tooltipdemo.md) |
| 0.24 | 1 | [A11yVisuallyHidden](spark-a11yvisuallyhidden.md) |
| 0.24 | 1 | [LightSwitch](../huntabyte-bits-ui/docs-lightswitch.md) |
| 0.24 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.24 | 1 | [LinkPreviewDemoTransition](../huntabyte-bits-ui/docs-linkpreviewdemotransition.md) |
| 0.24 | 1 | [AvatarDemo](../huntabyte-bits-ui/docs-avatardemo.md) |
| 0.24 | 1 | [SelectDemoCustomAnchor](../huntabyte-bits-ui/docs-selectdemocustomanchor.md) |
| 0.25 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.25 | 1 | [A11yRating](spark-a11yrating.md) |
| 0.25 | 2 | [AntdProvider](../ant-design-antd-style/antd-style-antdprovider.md), [RatingDisplayProvider](spark-ui-components-ratingdisplayprovider.md) |
| 0.25 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.25 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/a11y/pages/Skeleton.tsx`
- Read on 2026-12-02
- Fingerprint `c4ce7a2a501e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
