---
component: leboncoin/spark-web#e2e/a11y/pages/Dropdown.tsx:A11yDropdown
name: A11yDropdown
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 56.56
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 0.9474
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.3
  i18n: 0
  performance: 0.3107
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - import-hygiene
  - license-compatibility
  - light-dependencies
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/a11y/pages/ProgressTracker.tsx:A11yProgressTracker
  - leboncoin/spark-web#e2e/a11y/pages/CircularMeter.tsx:A11yCircularMeter
  - leboncoin/spark-web#e2e/a11y/pages/Meter.tsx:A11yMeter
  - leboncoin/spark-web#e2e/a11y/pages/FormField.tsx:A11yFormField
  - leboncoin/spark-web#e2e/a11y/pages/Combobox.tsx:A11yCombobox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: eea337cb89cc
---

# A11yDropdown

[← all components](../../README.md) · 56.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11yDropdown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yDropdown"]{1.000, 1.000, 0.500, 0.300, 0.000, 0.311, 0.947, 0.297, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 0 of 2 · 2 could not be checked | 31%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 12 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 19% | The component delivers little code from outside its own repository. | The component delivers 418.9 KB of code from outside its repository, most of it from downshift, @floating-ui/core, prop-types. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

27 elements, nested 6 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
├─ div
│  └─ Dropdown
│     ├─ Dropdown.Trigger         name "Book"  ·  aria-label="Book"
│     │  ├─ Dropdown.LeadingIcon
│     │  │  └─ BookmarkFill
│     │  └─ Dropdown.Value
│     └─ Dropdown.Popover
│        └─ Dropdown.Items
│           ├─ Dropdown.Item      name "To Kill a Mockingbird"
│           ├─ Dropdown.Item      name "War and Peace"
│           ├─ Dropdown.Item      name "The Idiot"
│           ├─ Dropdown.Item      name "A Picture of Dorian Gray"
│           ├─ Dropdown.Item      name "1984"
│           └─ Dropdown.Item      name "Pride and Prejudice"
└─ div
   └─ Dropdown
      ├─ Dropdown.Trigger         name "Book"  ·  aria-label="Book"
      │  └─ Dropdown.Value
      └─ Dropdown.Popover
         └─ Dropdown.Items
            ├─ Dropdown.Item      name "To Kill a Mockingbird"
            ├─ Dropdown.Item      name "War and Peace"
            ├─ Dropdown.Item      name "The Idiot"
            ├─ Dropdown.Item      name "A Picture of Dorian Gray"
            ├─ Dropdown.Item      name "1984"
            └─ Dropdown.Item      name "Pride and Prejudice"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.
- (i) **Dropdown.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [BookmarkFill](spark-ui-icons-bookmarkfill.md) | `@spark-ui/icons/BookmarkFill` | 61.9 |
| Dropdown | `@spark-ui/components/dropdown` | _not audited_ |
| [Dropdown.Item](spark-ui-components-dropdown-item.md) | `@spark-ui/components/dropdown` | 76.0 |
| [Dropdown.Items](spark-ui-components-dropdown-items.md) | `@spark-ui/components/dropdown` | 76.1 |
| [Dropdown.LeadingIcon](spark-ui-components-dropdown-leadingicon.md) | `@spark-ui/components/dropdown` | 72.2 |
| [Dropdown.Popover](spark-ui-components-dropdown-popover.md) | `@spark-ui/components/dropdown` | 78.2 |
| [Dropdown.Trigger](spark-ui-components-dropdown-trigger.md) | `@spark-ui/components/dropdown` | 81.2 |
| [Dropdown.Value](spark-ui-components-dropdown-value.md) | `@spark-ui/components/dropdown` | 75.4 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11yDropdown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11yDropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yProgressTracker: [0.82, 0.77]
    A11yCircularMeter: [0.72, 0.90]
    A11yMeter: [0.59, 0.90]
    A11yFormField: [0.34, 0.25]
    A11yCombobox: [0.28, 0.50]
    A11yCollapsible: [0.23, 0.61]
    A11yCheckbox: [0.17, 0.22]
    A11yRadioGroup: [0.08, 0.20]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [A11yProgressTracker](spark-a11yprogresstracker.md) |
| 0.07 | 1 | [A11yCircularMeter](spark-a11ycircularmeter.md) |
| 0.08 | 1 | [A11yMeter](spark-a11ymeter.md) |
| 0.12 | 1 | [A11yFormField](spark-a11yformfield.md) |
| 0.13 | 1 | [A11yCombobox](spark-a11ycombobox.md) |
| 0.14 | 1 | [A11yCollapsible](spark-a11ycollapsible.md) |
| 0.15 | 1 | [A11yCheckbox](spark-a11ycheckbox.md) |
| 0.16 | 1 | [A11yRadioGroup](spark-a11yradiogroup.md) |
| 0.17 | 1 | [A11yBreadcrumb](spark-a11ybreadcrumb.md) |
| 0.17 | 1 | [A11yInputOTP](spark-a11yinputotp.md) |
| 0.18 | 1 | [A11yPagination](spark-a11ypagination.md) |
| 0.19 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.19 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.19 | 1 | [A11yTag](spark-a11ytag.md) |
| 0.19 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.19 | 1 | [A11yFileUpload](spark-a11yfileupload.md) |
| 0.20 | 1 | [A11ySelect](spark-a11yselect.md) |
| 0.20 | 1 | [A11yTabs](spark-a11ytabs.md) |
| 0.20 | 1 | [A11yStepper](spark-a11ystepper.md) |
| 0.20 | 1 | [A11ySwitch](spark-a11yswitch.md) |
| 0.21 | 1 | [A11yBadge](spark-a11ybadge.md) |
| 0.21 | 1 | [A11yAccordion](spark-a11yaccordion.md) |
| 0.21 | 1 | [A11yPopover](spark-a11ypopover.md) |
| 0.22 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.23 | 1 | [A11yRatingDisplay](spark-a11yratingdisplay.md) |
| 0.23 | 1 | [A11yMenu](spark-a11ymenu.md) |
| 0.23 | 1 | [A11yKbd](spark-a11ykbd.md) |
| 0.23 | 1 | [A11yAlertDialog](spark-a11yalertdialog.md) |
| 0.23 | 1 | [A11yIconButton](spark-a11yiconbutton.md) |
| 0.23 | 1 | [A11yDrawer](spark-a11ydrawer.md) |
| 0.23 | 1 | [A11yLinkBox](spark-a11ylinkbox.md) |
| 0.24 | 1 | [A11yInput](spark-a11yinput.md) |
| 0.25 | 1 | [A11yDialog](spark-a11ydialog.md) |
| 0.25 | 1 | [A11yButton](spark-a11ybutton.md) |
| 0.25 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.25 | 1 | [A11yChip](spark-a11ychip.md) |
| 0.25 | 1 | [A11yTextarea](spark-a11ytextarea.md) |
| 0.25 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.25 | 1 | [A11yDivider](spark-a11ydivider.md) |
| 0.25 | 1 | [Page](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |

## Where these numbers came from

- Source: `e2e/a11y/pages/Dropdown.tsx`
- Read on 2026-12-02
- Fingerprint `eea337cb89cc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
