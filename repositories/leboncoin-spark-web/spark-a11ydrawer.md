---
component: leboncoin/spark-web#e2e/a11y/pages/Drawer.tsx:A11yDrawer
name: A11yDrawer
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 55.59
dimensions:
  accessibility: 0.75
  api-design: 0.5
  code-quality: 0.9167
  composition: 0.375
  dependencies: 0.6486
  documentation: 0.3
  i18n: 0
  performance: 0.4286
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
  - keyboard-operability
  - license-compatibility
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/a11y/pages/Popover.tsx:A11yPopover
  - leboncoin/spark-web#e2e/a11y/pages/AlertDialog.tsx:A11yAlertDialog
  - leboncoin/spark-web#e2e/a11y/pages/Collapsible.tsx:A11yCollapsible
  - leboncoin/spark-web#e2e/a11y/pages/Button.tsx:A11yButton
  - leboncoin/spark-web#e2e/a11y/pages/Select.tsx:A11ySelect
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 4cf83bb79c13
---

# A11yDrawer

[← all components](../../README.md) · 55.6 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11yDrawer
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yDrawer"]{0.750, 1.000, 0.500, 0.300, 0.000, 0.429, 0.917, 0.649, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 3 of 4 | 75%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 2 of 5 | 30%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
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
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 7 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 24% | The component delivers 324.4 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, use-sync-external-store. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

18 elements, nested 7 deep: 4 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
└─ Drawer
   ├─ Drawer.Trigger
   │  └─ Button                    name "Terms & conditions"
   └─ Drawer.Portal
      ├─ Drawer.Overlay
      └─ Drawer.Content
         ├─ Drawer.Header
         │  └─ Drawer.Title        name "Terms & conditions"
         ├─ Drawer.Body
         │  ├─ Drawer.Description  name "Please review our terms and conditions"
         │  └─ p                   name "Lorem ipsum dolor sit amet, consectetur adipisc…"
         ├─ Drawer.Footer
         │  ├─ Button              name "Cancel"
         │  └─ div
         │     ├─ Button           name "Disagree"
         │     └─ Button           name "Submit"
         └─ Drawer.CloseButton     name "Close edit profile"  ·  aria-label="Close edit profile"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Drawer.Title** — Text written directly into the component, not through translation.
- (i) **Drawer.Description** — Text written directly into the component, not through translation.
- (i) **p** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button | `@spark-ui/components/button` | _not audited_ |
| Drawer | `@spark-ui/components/drawer` | _not audited_ |
| [Drawer.Body](spark-ui-components-drawer-body.md) | `@spark-ui/components/drawer` | 75.9 |
| [Drawer.CloseButton](spark-ui-components-drawer-closebutton.md) | `@spark-ui/components/drawer` | 80.6 |
| [Drawer.Content](spark-ui-components-drawer-content.md) | `@spark-ui/components/drawer` | 76.7 |
| [Drawer.Description](spark-ui-components-drawer-description.md) | `@spark-ui/components/drawer` | 72.5 |
| [Drawer.Footer](spark-ui-components-drawer-footer.md) | `@spark-ui/components/drawer` | 74.7 |
| [Drawer.Header](spark-ui-components-drawer-header.md) | `@spark-ui/components/drawer` | 76.7 |
| [Drawer.Overlay](spark-ui-components-drawer-overlay.md) | `@spark-ui/components/drawer` | 73.9 |
| [Drawer.Portal](spark-ui-components-drawer-portal.md) | `@spark-ui/components/drawer` | 66.8 |
| [Drawer.Title](spark-ui-components-drawer-title.md) | `@spark-ui/components/drawer` | 73.9 |
| [Drawer.Trigger](spark-ui-components-drawer-trigger.md) | `@spark-ui/components/drawer` | 80.3 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11yDrawer
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11yDrawer: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yPopover: [0.82, 0.50]
    A11yAlertDialog: [0.17, 0.10]
    A11yCollapsible: [0.14, 0.90]
    A11yButton: [0.14, 0.10]
    A11ySelect: [0.13, 0.50]
    A11yInput: [0.12, 0.50]
    A11yCard: [0.08, 0.90]
    A11yFileUpload: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.06 | 1 | [A11yPopover](spark-a11ypopover.md) |
| 0.19 | 1 | [A11yAlertDialog](spark-a11yalertdialog.md) |
| 0.19 | 1 | [A11yCollapsible](spark-a11ycollapsible.md) |
| 0.19 | 1 | [A11yButton](spark-a11ybutton.md) |
| 0.19 | 1 | [A11ySelect](spark-a11yselect.md) |
| 0.20 | 1 | [A11yInput](spark-a11yinput.md) |
| 0.20 | 1 | [A11yCard](spark-a11ycard.md) |
| 0.20 | 1 | [A11yFileUpload](spark-a11yfileupload.md) |
| 0.20 | 1 | [A11yDialog](spark-a11ydialog.md) |
| 0.21 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.22 | 1 | [A11yTextarea](spark-a11ytextarea.md) |
| 0.22 | 1 | [A11yTabs](spark-a11ytabs.md) |
| 0.23 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.23 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.23 | 1 | [A11yBadge](spark-a11ybadge.md) |
| 0.23 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.23 | 1 | [A11yDropdown](spark-a11ydropdown.md) |
| 0.24 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.24 | 1 | [A11yAccordion](spark-a11yaccordion.md) |
| 0.24 | 1 | [A11yFormField](spark-a11yformfield.md) |
| 0.25 | 1 | [A11yProgressTracker](spark-a11yprogresstracker.md) |
| 0.25 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.25 | 1 | [A11yCheckbox](spark-a11ycheckbox.md) |
| 0.25 | 1 | [A11yCircularMeter](spark-a11ycircularmeter.md) |
| 0.25 | 1 | [A11yMeter](spark-a11ymeter.md) |
| 0.26 | 1 | [A11yLinkBox](spark-a11ylinkbox.md) |
| 0.26 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.26 | 1 | [A11yRadioGroup](spark-a11yradiogroup.md) |
| 0.27 | 1 | [DocsPager](../huntabyte-bits-ui/docs-docspager.md) |
| 0.27 | 1 | [DropdownWithinDialog](spark-dropdownwithindialog.md) |
| 0.27 | 1 | [A11yTag](spark-a11ytag.md) |
| 0.27 | 1 | [A11yBreadcrumb](spark-a11ybreadcrumb.md) |
| 0.28 | 1 | [A11yMenu](spark-a11ymenu.md) |
| 0.28 | 1 | [A11yCombobox](spark-a11ycombobox.md) |
| 0.28 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.28 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.28 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.28 | 1 | [A11yPagination](spark-a11ypagination.md) |
| 0.29 | 1 | [A11yVisuallyHidden](spark-a11yvisuallyhidden.md) |

## Where these numbers came from

- Source: `e2e/a11y/pages/Drawer.tsx`
- Read on 2026-12-02
- Fingerprint `4cf83bb79c13`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
