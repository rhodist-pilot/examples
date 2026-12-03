---
component: leboncoin/spark-web#documentation/components/AnimatedHero.tsx:AnimatedHero
name: AnimatedHero
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.31
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 1
  composition: 0.625
  dependencies: 0.6486
  documentation: 0.0714
  i18n: 0
  performance: 0.4286
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - component-description
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - input-documentation
  - license-compatibility
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#packages/components/src/progress-tracker/ProgressTrackerStepLabel.tsx:ProgressTracker.StepLabel
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-tether.svelte:TooltipDemoTether
  - rhodist-pilot/primitives#apps/ssr-testing/app/alert-dialog/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/rsc/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/tabs/page.tsx:Page
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 2e286f1685e4
---

# AnimatedHero

[← all components](../../README.md) · 57.3 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AnimatedHero
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["AnimatedHero"]{1.000, 0.800, 0.071, 0.000, 0.429, 1.000, 0.649, 0.000, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 1 | 43%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 65%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 8 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 29% | The component delivers 239.8 KB of code from outside its repository, most of it from gsap, @gsap/react. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
p           name ""
├─ span     name "Create"
├─ span
│  ├─ span
│  └─ span  name "accessible"
├─ span     name "React"
├─ span     name "apps"
├─ br
├─ span     name "with"
├─ span     name "ease"
└─ span     name "."
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **p** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (~) **br** — Rhodist could not tell what kind of element \<br> is.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title AnimatedHero
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AnimatedHero: [0.93, 0.50] radius: 8, color: #1a7f37
    ProgressTracker.StepLabel: [0.82, 0.90]
    TooltipDemoTether: [0.26, 0.52]
    Page · repo/ssr-testing: [0.15, 0.43]
    Page · repo/ssr-testing: [0.14, 0.45]
    Page · repo/ssr-testing: [0.13, 0.52]
    DataAttrsValueContentMobile: [0.11, 0.54]
    DialogTooltipTest: [0.09, 0.73]
    Page · repo/ssr-testing: [0.08, 0.43]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.21 | 1 | [ProgressTracker.StepLabel](spark-ui-components-progresstracker-steplabel.md) |
| 0.25 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.25 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.25 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.25 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.26 | 1 | [DataAttrsValueContentMobile](../huntabyte-bits-ui/docs-dataattrsvaluecontentmobile.md) |
| 0.26 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toast-page-page.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.26 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.26 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.27 | 1 | [ProgressTracker.StepIndicator](spark-ui-components-progresstracker-stepindicator.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.27 | 1 | [WordCount](../tusen-ai-naive-ui/naive-ui-wordcount.md) |
| 0.27 | 1 | [MotionWrapper](../ant-design-ant-design/antd-motionwrapper.md) |
| 0.27 | 1 | [Table.BulkBarSelectedCount](spark-ui-components-table-bulkbarselectedcount.md) |
| 0.27 | 1 | [CssVarsDetailsMobile](../huntabyte-bits-ui/docs-cssvarsdetailsmobile.md) |
| 0.27 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.27 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.27 | 1 | [DialogDemoNested](../huntabyte-bits-ui/docs-dialogdemonested.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.27 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.27 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-react-forceportalroot.md) |
| 0.27 | 2 | [RatingDisplay.Count](spark-ui-components-ratingdisplay-count.md), [RatingDisplay.Value](spark-ui-components-ratingdisplay-value.md) |
| 0.28 | 3 | [ClearPressResponder](../adobe-react-spectrum/react-aria-interactions-clearpressresponder.md), [FormFieldProvider](spark-ui-components-formfieldprovider.md), [RadioGroupProvider](spark-ui-components-radiogroupprovider.md) |
| 0.28 | 1 | [ScrollAreaDemo](../huntabyte-bits-ui/docs-scrollareademo.md) |
| 0.28 | 2 | [MeterDemoCustom](../huntabyte-bits-ui/docs-meterdemocustom.md), [ProgressDemoCustom](../huntabyte-bits-ui/docs-progressdemocustom.md) |
| 0.28 | 2 | [Label](../radix-ui-primitives/radix-ui-react-label-label.md), [VisuallyHidden](../radix-ui-primitives/radix-ui-react-visually-hidden-visuallyhidden.md) |
| 0.28 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.28 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.28 | 1 | [Indent](../react-component-tree/rc-component-tree-indent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `documentation/components/AnimatedHero.tsx`
- Read on 2026-12-02
- Fingerprint `2e286f1685e4`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
