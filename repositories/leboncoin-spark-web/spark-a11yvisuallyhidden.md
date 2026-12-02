---
component: leboncoin/spark-web#e2e/a11y/pages/VisuallyHidden.tsx:A11yVisuallyHidden
name: A11yVisuallyHidden
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 58.68
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 0.9474
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.3
  i18n: 0
  performance: 0.6902
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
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
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/a11y/pages/Badge.tsx:A11yBadge
  - leboncoin/spark-web#e2e/a11y/pages/Button.tsx:A11yButton
  - leboncoin/spark-web#e2e/a11y/pages/Kbd.tsx:A11yKbd
  - leboncoin/spark-web#e2e/a11y/pages/Switch.tsx:A11ySwitch
  - leboncoin/spark-web#e2e/a11y/pages/Tag.tsx:A11yTag
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 65eecf55fc74
---

# A11yVisuallyHidden

[← all components](../../README.md) · 58.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11yVisuallyHidden
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yVisuallyHidden"]{1.000, 1.000, 0.500, 0.300, 0.000, 0.690, 0.947, 0.297, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 5 | 30%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 69% |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

6 elements, nested 5 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
└─ div
   └─ button             2 styles, 2 hardcoded
      ├─ i
      │  └─ Check
      └─ VisuallyHidden  name "Checkmark"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **button** — 2 hardcoded style values that could come from design tokens.
- (~) **i** — Rhodist could not tell what kind of element \<i> is.
- (i) **VisuallyHidden** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Check | `@spark-ui/icons/Check` | _not audited_ |
| VisuallyHidden | `@spark-ui/components/visually-hidden` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11yVisuallyHidden
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11yVisuallyHidden: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yBadge: [0.82, 0.35]
    A11yButton: [0.63, 0.10]
    A11yKbd: [0.49, 0.31]
    A11ySwitch: [0.45, 0.53]
    A11yTag: [0.43, 0.31]
    A11yTextarea: [0.40, 0.42]
    A11yCheckbox: [0.32, 0.29]
    A11yStepper: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [A11yBadge](spark-a11ybadge.md) |
| 0.20 | 1 | [A11yButton](spark-a11ybutton.md) |
| 0.21 | 1 | [A11yKbd](spark-a11ykbd.md) |
| 0.21 | 1 | [A11ySwitch](spark-a11yswitch.md) |
| 0.21 | 1 | [A11yTag](spark-a11ytag.md) |
| 0.22 | 1 | [A11yTextarea](spark-a11ytextarea.md) |
| 0.22 | 1 | [A11yCheckbox](spark-a11ycheckbox.md) |
| 0.24 | 1 | [A11yStepper](spark-a11ystepper.md) |
| 0.24 | 1 | [A11yPagination](spark-a11ypagination.md) |
| 0.24 | 1 | [A11ySkeleton](spark-a11yskeleton.md) |
| 0.24 | 1 | [SiteHeader](../huntabyte-bits-ui/docs-siteheader.md) |
| 0.24 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.24 | 1 | [A11yChip](spark-a11ychip.md) |
| 0.24 | 1 | [A11yLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.24 | 1 | [A11yDivider](spark-a11ydivider.md) |
| 0.25 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.25 | 1 | [A11ySpinner](spark-a11yspinner.md) |
| 0.25 | 1 | [A11yFormField](spark-a11yformfield.md) |
| 0.25 | 1 | [A11yToast](spark-a11ytoast.md) |
| 0.25 | 1 | [A11yInput](spark-a11yinput.md) |
| 0.25 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.25 | 1 | [A11yFileUpload](spark-a11yfileupload.md) |
| 0.25 | 1 | [A11yBreadcrumb](spark-a11ybreadcrumb.md) |
| 0.26 | 1 | [A11ySlider](spark-a11yslider.md) |
| 0.26 | 1 | [A11yIcon](spark-a11yicon.md) |
| 0.27 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.27 | 1 | [A11yIconButton](spark-a11yiconbutton.md) |
| 0.27 | 1 | [A11yAvatar](spark-a11yavatar.md) |
| 0.27 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.27 | 1 | [DialogShadowFieldTest](../sveltejs-kit/tests-dialogshadowfieldtest.md) |
| 0.27 | 1 | [A11yRatingDisplay](spark-a11yratingdisplay.md) |
| 0.28 | 1 | [A11yRadioGroup](spark-a11yradiogroup.md) |
| 0.28 | 1 | [A11yAlertDialog](spark-a11yalertdialog.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.28 | 1 | [NavBottom](../ng-zorro-ng-zorro-antd/ng-zorro-antd-navbottom.md) |
| 0.28 | 1 | [A11yDropdown](spark-a11ydropdown.md) |
| 0.28 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.28 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.29 | 1 | [A11yDrawer](spark-a11ydrawer.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/a11y/pages/VisuallyHidden.tsx`
- Read on 2026-12-02
- Fingerprint `65eecf55fc74`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
