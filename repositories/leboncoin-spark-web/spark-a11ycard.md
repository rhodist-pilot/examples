---
component: leboncoin/spark-web#e2e/a11y/pages/Card.tsx:A11yCard
name: A11yCard
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 59.72
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 0.9474
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.3
  i18n: 0
  performance: 0.8818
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
  - leboncoin/spark-web#e2e/a11y/pages/Drawer.tsx:A11yDrawer
  - leboncoin/spark-web#e2e/a11y/pages/Popover.tsx:A11yPopover
  - leboncoin/spark-web#e2e/a11y/pages/AlertDialog.tsx:A11yAlertDialog
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-controlled-trigger-id.svelte:TooltipDemoControlledTriggerId
  - leboncoin/spark-web#e2e/a11y/pages/Dialog.tsx:A11yDialog
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b829c89f9a9d
---

# A11yCard

[← all components](../../README.md) · 59.7 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11yCard
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yCard"]{1.000, 1.000, 0.500, 0.300, 0.000, 0.882, 0.947, 0.297, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 5 of 5 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 5 | 30%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 | 88% |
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

19 elements, nested 7 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section                        text from computed
├─ Card
│  └─ Card.Content
│     └─ p                     name "All about pandas"
├─ Card
│  └─ button
│     └─ Card.Content
│        └─ p                  name "All about pandas"
├─ Card
│  └─ a
│     └─ Card.Content
│        └─ p                  name "All about pandas"
└─ LinkBox
   └─ Card
      └─ Card.Content
         ├─ LinkBox.Link       name "All about pandas"
         └─ p                  name "Read about"
            └─ LinkBox.Raised
               └─ TextLink     name "Panda"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **p** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **LinkBox.Link** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **TextLink** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Card | `@spark-ui/components/card` | _not audited_ |
| [Card.Content](spark-ui-components-card-content.md) | `@spark-ui/components/card` | 82.0 |
| [LinkBox](spark-ui-components-linkbox.md) | `@spark-ui/components/link-box` | 78.2 |
| [LinkBox.Link](spark-ui-components-linkbox-link.md) | `@spark-ui/components/link-box` | 79.2 |
| [LinkBox.Raised](spark-ui-components-linkbox-raised.md) | `@spark-ui/components/link-box` | 77.9 |
| TextLink | `@spark-ui/components/text-link` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11yCard
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11yCard: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yDrawer: [0.82, 0.28]
    A11yPopover: [0.70, 0.29]
    A11yAlertDialog: [0.44, 0.10]
    TooltipDemoControlledTriggerId: [0.26, 0.61]
    A11yDialog: [0.21, 0.28]
    A11yTextLink: [0.19, 0.21]
    A11yAccordion: [0.10, 0.48]
    A11yFileUpload: [0.08, 0.26]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.20 | 1 | [A11yDrawer](spark-a11ydrawer.md) |
| 0.21 | 1 | [A11yPopover](spark-a11ypopover.md) |
| 0.24 | 1 | [A11yAlertDialog](spark-a11yalertdialog.md) |
| 0.25 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.25 | 1 | [A11yDialog](spark-a11ydialog.md) |
| 0.26 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.26 | 1 | [A11yAccordion](spark-a11yaccordion.md) |
| 0.27 | 1 | [A11yFileUpload](spark-a11yfileupload.md) |
| 0.27 | 1 | [A11yCollapsible](spark-a11ycollapsible.md) |
| 0.28 | 1 | [A11yButton](spark-a11ybutton.md) |
| 0.28 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.28 | 1 | [A11yTabs](spark-a11ytabs.md) |
| 0.28 | 1 | [A11ySelect](spark-a11yselect.md) |
| 0.29 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.29 | 2 | [OneSlidePerMove](spark-oneslidepermove.md), [TwoSlidesPerPage](spark-twoslidesperpage.md) |
| 0.29 | 1 | [A11yVisuallyHidden](spark-a11yvisuallyhidden.md) |
| 0.30 | 1 | [A11yFormField](spark-a11yformfield.md) |
| 0.30 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.30 | 1 | [A11yInput](spark-a11yinput.md) |
| 0.30 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.30 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.30 | 1 | [A11yDropdown](spark-a11ydropdown.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.30 | 1 | [A11yMenu](spark-a11ymenu.md) |
| 0.30 | 1 | [A11yBadge](spark-a11ybadge.md) |
| 0.30 | 1 | [A11yBreadcrumb](spark-a11ybreadcrumb.md) |
| 0.30 | 1 | [A11yCheckbox](spark-a11ycheckbox.md) |
| 0.30 | 1 | [SiteHeader](../huntabyte-bits-ui/docs-siteheader.md) |
| 0.31 | 1 | [A11yTextarea](spark-a11ytextarea.md) |
| 0.31 | 1 | [App](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.31 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.31 | 1 | [A11yLinkBox](spark-a11ylinkbox.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.31 | 1 | [A11yRadioGroup](spark-a11yradiogroup.md) |
| 0.32 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accordion-page-page.md) |
| 0.32 | 1 | [A11yProgressTracker](spark-a11yprogresstracker.md) |
| 0.32 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.32 | 1 | [SlideOver](../tailwindlabs-headlessui/playground-vue-slideover.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/a11y/pages/Card.tsx`
- Read on 2026-12-02
- Fingerprint `b829c89f9a9d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
