---
component: huntabyte/bits-ui#docs/src/lib/components/site-header.svelte:SiteHeader
name: SiteHeader
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 59.17
dimensions:
  accessibility: 0.6923
  api-design: 0.5
  code-quality: 0.9167
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 1
  resilience: null
  security: 0.8696
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - import-hygiene
  - link-name
  - state-coverage
  - style-overrides
  - test-existence
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - leboncoin/spark-web#e2e/a11y/pages/Badge.tsx:A11yBadge
  - leboncoin/spark-web#e2e/a11y/pages/Textarea.tsx:A11yTextarea
  - leboncoin/spark-web#e2e/a11y/pages/Button.tsx:A11yButton
  - leboncoin/spark-web#e2e/a11y/pages/Kbd.tsx:A11yKbd
  - leboncoin/spark-web#e2e/a11y/pages/Switch.tsx:A11ySwitch
contract: 0.1.0
ir: 0.30.0
rhodist: source-144cbd3ed743
fingerprint: dc8c881ee1f1
---

# SiteHeader

[← all components](../../README.md) · 59.2 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title SiteHeader
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Composition & Integration"], a9["Security"]
  curve c["SiteHeader"]{0.692, 1.000, 0.500, 0.000, 0.000, 1.000, 0.917, 1.000, 0.375, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 69%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 1 | 100% |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 2 | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Link names | Accessibility | 0% | Every link has a name assistive technology can announce. | Give every link a name assistive technology can announce, one that says where it goes: visible text, a labeling attribute, or a labeling relationship. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 28% | The component delivers 256.0 KB of code from outside its repository, most of it from tailwind-variants, phosphor-svelte, runed. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What it renders

12 elements, nested 6 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
header
└─ div
   └─ div
      ├─ div
      │  ├─ MobileNav
      │  ├─ a
      │  │  └─ Logo
      │  └─ Search
      └─ div
         ├─ Button.Root
         │  └─ Github
         └─ LightSwitch
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **a** — Interactive, with no accessible name.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button.Root | `bits-ui` | _not audited_ |
| Github | `#icons/github.svelte` | _not audited_ |
| [LightSwitch](docs-lightswitch.md) | `#lib/components/light-switch.svelte` | 60.6 |
| Logo | `#icons/index.js` | _not audited_ |
| [MobileNav](docs-mobilenav.md) | `#lib/components/navigation/mobile-nav.svelte` | 53.5 |
| Search | `./search.svelte` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title SiteHeader
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    SiteHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yBadge: [0.82, 0.31]
    A11yTextarea: [0.53, 0.45]
    A11yButton: [0.51, 0.10]
    A11yKbd: [0.43, 0.26]
    A11ySwitch: [0.37, 0.53]
    A11yTag: [0.22, 0.26]
    A11ySkeleton: [0.17, 0.41]
    A11yToast: [0.08, 0.41]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.17 | 1 | [A11yBadge](../leboncoin-spark-web/spark-a11ybadge.md) |
| 0.19 | 1 | [A11yTextarea](../leboncoin-spark-web/spark-a11ytextarea.md) |
| 0.19 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.20 | 1 | [A11yKbd](../leboncoin-spark-web/spark-a11ykbd.md) |
| 0.20 | 1 | [A11ySwitch](../leboncoin-spark-web/spark-a11yswitch.md) |
| 0.21 | 1 | [A11yTag](../leboncoin-spark-web/spark-a11ytag.md) |
| 0.22 | 1 | [A11ySkeleton](../leboncoin-spark-web/spark-a11yskeleton.md) |
| 0.22 | 1 | [A11yToast](../leboncoin-spark-web/spark-a11ytoast.md) |
| 0.22 | 1 | [A11yStepper](../leboncoin-spark-web/spark-a11ystepper.md) |
| 0.22 | 1 | [A11yChip](../leboncoin-spark-web/spark-a11ychip.md) |
| 0.23 | 1 | [A11yDivider](../leboncoin-spark-web/spark-a11ydivider.md) |
| 0.23 | 1 | [A11yCheckbox](../leboncoin-spark-web/spark-a11ycheckbox.md) |
| 0.23 | 1 | [PortalDemo](docs-portaldemo.md) |
| 0.23 | 1 | [A11ySpinner](../leboncoin-spark-web/spark-a11yspinner.md) |
| 0.23 | 1 | [A11ySlider](../leboncoin-spark-web/spark-a11yslider.md) |
| 0.23 | 1 | [A11yPagination](../leboncoin-spark-web/spark-a11ypagination.md) |
| 0.24 | 1 | [A11yAvatar](../leboncoin-spark-web/spark-a11yavatar.md) |
| 0.24 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.24 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.24 | 1 | [A11yVisuallyHidden](../leboncoin-spark-web/spark-a11yvisuallyhidden.md) |
| 0.24 | 1 | [A11yIcon](../leboncoin-spark-web/spark-a11yicon.md) |
| 0.24 | 1 | [A11yLabel](../leboncoin-spark-ios/spark-a11ylabel.md) |
| 0.24 | 1 | [A11yBreadcrumb](../leboncoin-spark-web/spark-a11ybreadcrumb.md) |
| 0.25 | 1 | [A11yInput](../leboncoin-spark-web/spark-a11yinput.md) |
| 0.25 | 2 | [ContextMenuDemoTransition](docs-contextmenudemotransition.md), [TooltipDemo](docs-tooltipdemo.md) |
| 0.25 | 1 | [A11yIconButton](../leboncoin-spark-web/spark-a11yiconbutton.md) |
| 0.25 | 1 | [A11yRatingDisplay](../leboncoin-spark-web/spark-a11yratingdisplay.md) |
| 0.25 | 1 | [A11yFormField](../leboncoin-spark-web/spark-a11yformfield.md) |
| 0.26 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.26 | 1 | [LightSwitch](docs-lightswitch.md) |
| 0.26 | 1 | [AvatarDemo](docs-avatardemo.md) |
| 0.26 | 1 | [A11yFileUpload](../leboncoin-spark-web/spark-a11yfileupload.md) |
| 0.26 | 1 | [SelectDemoCustomAnchor](docs-selectdemocustomanchor.md) |
| 0.26 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.26 | 1 | [CollapsibleDemoTransitions](docs-collapsibledemotransitions.md) |
| 0.26 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.27 | 1 | [A11yTextLink](../leboncoin-spark-web/spark-a11ytextlink.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/site-header.svelte`
- Read on 2026-12-04
- Fingerprint `dc8c881ee1f1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
