---
component: leboncoin/spark-web#e2e/components/form/index.tsx:DrawerForm
name: DrawerForm
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 63.45
dimensions:
  accessibility: 0.75
  api-design: 0.5
  code-quality: 0.9167
  composition: 0.375
  dependencies: 0.6486
  documentation: 0.1
  i18n: 0
  performance: 0.4286
  resilience: null
  security: 1
  testing: 0.7692
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - keyboard-operability
  - license-compatibility
  - state-coverage
  - style-overrides
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - leboncoin/spark-web#e2e/components/form/index.tsx:DialogForm
  - rhodist-pilot/primitives#apps/ssr-testing/app/navigation-menu/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/tooltip/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/dialog/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/popover/page.tsx:Page
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e609a1558c82
---

# DrawerForm

[← all components](../../README.md) · 63.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title DrawerForm
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["DrawerForm"]{0.750, 1.000, 0.500, 0.100, 0.769, 0.429, 0.917, 0.649, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 1 of 5 | 10%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 77% |
| Performance | 0.05 | 60% | 0 of 1 | 43%, below threshold |
| Code Quality | 0.08 | 70% | 5 of 6 | 92% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 65%, below threshold |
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
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| License compatibility | Dependencies | 0% | Every dependency carries a license the organization allows. | Replace the dependencies carrying disallowed licenses: @gsap/react (SEE LICENSE AT https://gsap.com/standard-license), gsap (Standard 'no charge' license: https://gsap.com/standard-license.). |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 2 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 12% | The component delivers 729.0 KB of code from outside its repository, most of it from @base-ui/react, downshift, @base-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 5 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Drawer
├─ Drawer.Trigger
│  └─ Button                 name "Open drawer form"
└─ Drawer.Portal
   ├─ Drawer.Overlay
   └─ Drawer.Content
      ├─ Drawer.Header
      │  └─ Drawer.Title     name "Drawer form"
      ├─ SparkForm
      └─ Drawer.CloseButton  name "Close drawer"  ·  aria-label="Close drawer"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Drawer.Title** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button | `@spark-ui/components/button` | _not audited_ |
| Drawer | `@spark-ui/components/drawer` | _not audited_ |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | `@spark-ui/components/drawer` | 80.6 |
| [Drawer.Content](spark-ui-components-drawer-content.md) | `@spark-ui/components/drawer` | 76.7 |
| [Drawer.Header](spark-ui-components-drawer-header.md) | `@spark-ui/components/drawer` | 76.7 |
| [Drawer.Overlay](spark-ui-components-drawer-overlay.md) | `@spark-ui/components/drawer` | 73.9 |
| [Drawer.Portal](spark-ui-components-drawer-portal.md) | `@spark-ui/components/drawer` | 66.8 |
| [Drawer.Title](spark-ui-components-drawer-title.md) | `@spark-ui/components/drawer` | 73.9 |
| [Drawer.Trigger](spark-ui-components-drawer-trigger.md) | `@spark-ui/components/drawer` | 80.3 |
| SparkForm | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [DialogForm](spark-dialogform.md) | identical |

## How it compares

```mermaid
quadrantChart
    title DrawerForm
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    DrawerForm +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Page · repo/ssr-testing: [0.82, 0.10]
    Page · repo/ssr-testing: [0.56, 0.10]
    Page · repo/ssr-testing: [0.49, 0.10]
    Page · repo/ssr-testing: [0.46, 0.10]
    Page · repo/ssr-testing: [0.30, 0.10]
    Page · repo/ssr-testing: [0.22, 0.10]
    Page · repo/ssr-testing: [0.21, 0.10]
    Page · repo/ssr-testing: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [DialogForm](spark-dialogform.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tooltip-page-page.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-hover-card-page-page.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toast-page-page.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.19 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.20 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-scroll-area-page-page.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-context-menu-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dropdown-menu-page-page.md) |
| 0.22 | 1 | [Meter.Track](spark-ui-components-meter-track.md) |
| 0.22 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slider-page-page.md) |
| 0.23 | 2 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.23 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.23 | 1 | [FieldRoot](../mui-base-ui/base-ui-react-fieldroot.md) |
| 0.23 | 2 | [OneSlidePerMove](spark-oneslidepermove.md), [TwoSlidesPerPage](spark-twoslidesperpage.md) |
| 0.23 | 1 | [ProgressTrackerTrackView](../leboncoin-spark-ios/sparkcomponentprogresstracker-progresstrackertrackview.md) |
| 0.23 | 2 | [Carousel.NextButton](spark-ui-components-carousel-nextbutton.md), [Carousel.PrevButton](spark-ui-components-carousel-prevbutton.md) |
| 0.23 | 3 | [TextareaGroup.LeadingIcon](spark-ui-components-textareagroup-leadingicon.md), [TextareaGroup.TrailingIcon](spark-ui-components-textareagroup-trailingicon.md), [Upload](../react-component-upload/rc-component-upload-upload.md) |
| 0.23 | 1 | [SliderThumbProvider](../radix-ui-primitives/radix-ui-react-slider-sliderthumbprovider.md) |
| 0.24 | 1 | [TooltipPopoverTest](../sveltejs-kit/tests-tooltippopovertest.md) |
| 0.24 | 1 | [ContextMenuNestedTest](../sveltejs-kit/tests-contextmenunestedtest.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/components/form/index.tsx`
- Read on 2026-12-02
- Fingerprint `e609a1558c82`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
