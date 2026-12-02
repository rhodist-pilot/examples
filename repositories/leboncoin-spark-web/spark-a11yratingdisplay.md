---
component: leboncoin/spark-web#e2e/a11y/pages/RatingDisplay.tsx:A11yRatingDisplay
name: A11yRatingDisplay
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 62.58
dimensions:
  accessibility: 1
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
  - leboncoin/spark-web#e2e/a11y/pages/Stepper.tsx:A11yStepper
  - leboncoin/spark-web#e2e/a11y/pages/Pagination.tsx:A11yPagination
  - leboncoin/spark-web#e2e/a11y/pages/Breadcrumb.tsx:A11yBreadcrumb
  - leboncoin/spark-web#e2e/a11y/pages/Rating.tsx:A11yRating
  - leboncoin/spark-web#e2e/a11y/pages/Chip.tsx:A11yChip
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: f5a70290b7ac
---

# A11yRatingDisplay

[← all components](../../README.md) · 62.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11yRatingDisplay
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["A11yRatingDisplay"]{1.000, 1.000, 0.500, 0.300, 0.000, 0.882, 0.947, 0.297, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 2 of 2 | 100% |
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

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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

11 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
├─ RatingDisplay           name "Rating: 3.5 out of 5, based on 128 reviews"  ·  aria-label="Rating: 3.5 out of 5, based on 128 reviews"
│  ├─ RatingDisplay.Stars
│  ├─ RatingDisplay.Value
│  └─ RatingDisplay.Count
├─ RatingDisplay           name "Rating: 4 out of 5"  ·  aria-label="Rating: 4 out of 5"
│  ├─ RatingDisplay.Stars
│  └─ RatingDisplay.Value
└─ RatingDisplay           name "Rating: 2.3 out of 5"  ·  aria-label="Rating: 2.3 out of 5"
   ├─ RatingDisplay.Stars
   └─ RatingDisplay.Value
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RatingDisplay | `@spark-ui/components/rating-display` | _not audited_ |
| [RatingDisplay.Count](spark-ui-components-ratingdisplay-count.md) | `@spark-ui/components/rating-display` | 82.4 |
| [RatingDisplay.Stars](spark-ui-components-ratingdisplay-stars.md) | `@spark-ui/components/rating-display` | 78.3 |
| [RatingDisplay.Value](spark-ui-components-ratingdisplay-value.md) | `@spark-ui/components/rating-display` | 87.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11yRatingDisplay
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11yRatingDisplay: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yStepper: [0.82, 0.47]
    A11yPagination: [0.66, 0.36]
    A11yBreadcrumb: [0.49, 0.38]
    A11yRating: [0.34, 0.50]
    A11yChip: [0.27, 0.10]
    A11yDivider: [0.21, 0.14]
    A11ySwitch: [0.08, 0.36]
    A11yToast: [0.08, 0.24]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.11 | 1 | [A11yStepper](spark-a11ystepper.md) |
| 0.12 | 1 | [A11yPagination](spark-a11ypagination.md) |
| 0.13 | 1 | [A11yBreadcrumb](spark-a11ybreadcrumb.md) |
| 0.13 | 1 | [A11yRating](spark-a11yrating.md) |
| 0.13 | 1 | [A11yChip](spark-a11ychip.md) |
| 0.14 | 1 | [A11yDivider](spark-a11ydivider.md) |
| 0.14 | 1 | [A11ySwitch](spark-a11yswitch.md) |
| 0.14 | 1 | [A11yToast](spark-a11ytoast.md) |
| 0.17 | 1 | [A11yBadge](spark-a11ybadge.md) |
| 0.17 | 1 | [A11yKbd](spark-a11ykbd.md) |
| 0.18 | 1 | [A11ySlider](spark-a11yslider.md) |
| 0.18 | 1 | [A11yAvatar](spark-a11yavatar.md) |
| 0.18 | 1 | [A11yTag](spark-a11ytag.md) |
| 0.19 | 1 | [A11yMeter](spark-a11ymeter.md) |
| 0.20 | 1 | [A11yIcon](spark-a11yicon.md) |
| 0.20 | 1 | [A11yCheckbox](spark-a11ycheckbox.md) |
| 0.20 | 1 | [A11yIconButton](spark-a11yiconbutton.md) |
| 0.21 | 1 | [A11yCircularMeter](spark-a11ycircularmeter.md) |
| 0.21 | 1 | [A11yInputOTP](spark-a11yinputotp.md) |
| 0.21 | 1 | [A11yTextarea](spark-a11ytextarea.md) |
| 0.21 | 1 | [A11ySkeleton](spark-a11yskeleton.md) |
| 0.21 | 1 | [A11yProgressTracker](spark-a11yprogresstracker.md) |
| 0.21 | 1 | [A11ySpinner](spark-a11yspinner.md) |
| 0.22 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.22 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.23 | 1 | [A11yDropdown](spark-a11ydropdown.md) |
| 0.23 | 1 | [A11yFormField](spark-a11yformfield.md) |
| 0.23 | 1 | [Card](../tusen-ai-naive-ui/naive-ui-card.md) |
| 0.23 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.23 | 1 | [A11yInput](spark-a11yinput.md) |
| 0.23 | 1 | [AccordionContent](../radix-ui-primitives/radix-ui-react-accordion-accordioncontent.md) |
| 0.24 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.24 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-hover-card-page-page.md) |
| 0.24 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.24 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.24 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.24 | 1 | [PageHeader](../huntabyte-bits-ui/docs-pageheader.md) |
| 0.24 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/a11y/pages/RatingDisplay.tsx`
- Read on 2026-12-02
- Fingerprint `f5a70290b7ac`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
