---
component: leboncoin/spark-web#e2e/a11y/pages/Menu.tsx:A11yMenu
name: A11yMenu
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 51.51
dimensions:
  accessibility: 0.5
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
  - leboncoin/spark-web#e2e/a11y/pages/RadioGroup.tsx:A11yRadioGroup
  - leboncoin/spark-web#e2e/a11y/pages/AlertDialog.tsx:A11yAlertDialog
  - leboncoin/spark-web#e2e/a11y/pages/Breadcrumb.tsx:A11yBreadcrumb
  - leboncoin/spark-web#e2e/a11y/pages/Dropdown.tsx:A11yDropdown
  - leboncoin/spark-web#e2e/a11y/pages/Tabs.tsx:A11yTabs
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1349ffd8b741
---

# A11yMenu

[← all components](../../README.md) · 51.5 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title A11yMenu
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["A11yMenu"]{0.500, 1.000, 0.500, 0.300, 0.000, 0.429, 0.917, 0.649, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 17 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 12% | The component delivers 751.5 KB of code from outside its repository, most of it from @base-ui/react, @base-ui/utils, @floating-ui/core. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

34 elements, nested 9 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
section
└─ Menu
   ├─ Menu.Trigger
   │  └─ Button                        name "Complete Menu"
   └─ Menu.Portal
      └─ Menu.Positioner
         └─ Menu.Popup
            ├─ Menu.Item               name "New File"
            ├─ Menu.Item               name "New Window"
            ├─ Menu.Separator
            ├─ Menu.Submenu
            │  ├─ Menu.SubmenuTrigger  name "Open Recent"
            │  └─ Menu.Positioner
            │     └─ Menu.Popup
            │        ├─ Menu.Item      name "Document 1"
            │        └─ Menu.Item      name "Document 2"
            ├─ Menu.Separator
            ├─ Menu.Group
            │  ├─ Menu.GroupLabel      name "Sort By"
            │  └─ Menu.RadioGroup
            │     ├─ Menu.RadioItem    name "Date"
            │     ├─ Menu.RadioItem    name "Name"
            │     └─ Menu.RadioItem    name "Type"
            ├─ Menu.Separator
            ├─ Menu.Group
            │  ├─ Menu.GroupLabel      name "Display Options"
            │  ├─ Menu.CheckboxItem    name "Show Bookmarks"
            │  └─ Menu.CheckboxItem    name "Show Full URLs"
            ├─ Menu.Separator
            ├─ Menu.LinkItem           name "Spark Design System"
            ├─ Menu.LinkItem           name "Spark GitHub"
            ├─ Menu.Separator
            ├─ Menu.Item               name "Export (Disabled)"
            └─ Menu.Item               name "Exit"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Menu.Item** — Text written directly into the component, not through translation.
- (i) **Menu.Item** — Text written directly into the component, not through translation.
- (i) **Menu.SubmenuTrigger** — Text written directly into the component, not through translation.
- (i) **Menu.Item** — Text written directly into the component, not through translation.
- (i) **Menu.Item** — Text written directly into the component, not through translation.
- (i) **Menu.GroupLabel** — Text written directly into the component, not through translation.
- (i) **Menu.RadioItem** — Text written directly into the component, not through translation.
- (i) **Menu.RadioItem** — Text written directly into the component, not through translation.
- (i) **Menu.RadioItem** — Text written directly into the component, not through translation.
- (i) **Menu.GroupLabel** — Text written directly into the component, not through translation.
- (i) **Menu.CheckboxItem** — Text written directly into the component, not through translation.
- (i) **Menu.CheckboxItem** — Text written directly into the component, not through translation.
- (i) **Menu.LinkItem** — Text written directly into the component, not through translation.
- (i) **Menu.LinkItem** — Text written directly into the component, not through translation.
- (i) **Menu.Item** — Text written directly into the component, not through translation.
- (i) **Menu.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button | `@spark-ui/components/button` | _not audited_ |
| Menu | `@spark-ui/components/menu` | _not audited_ |
| [Menu.CheckboxItem](spark-ui-components-menu-checkboxitem.md) | `@spark-ui/components/menu` | 83.0 |
| [Menu.Group](spark-ui-components-menu-group.md) | `@spark-ui/components/menu` | 78.5 |
| [Menu.GroupLabel](spark-ui-components-menu-grouplabel.md) | `@spark-ui/components/menu` | 80.9 |
| Menu.Item | `@spark-ui/components/menu` | _not audited_ |
| [Menu.LinkItem](spark-ui-components-menu-linkitem.md) | `@spark-ui/components/menu` | 82.9 |
| [Menu.Popup](spark-ui-components-menu-popup.md) | `@spark-ui/components/menu` | 80.9 |
| [Menu.Portal](spark-ui-components-menu-portal.md) | `@spark-ui/components/menu` | 81.5 |
| [Menu.Positioner](spark-ui-components-menu-positioner.md) | `@spark-ui/components/menu` | 78.5 |
| [Menu.RadioGroup](spark-ui-components-menu-radiogroup.md) | `@spark-ui/components/menu` | 81.5 |
| [Menu.RadioItem](spark-ui-components-menu-radioitem.md) | `@spark-ui/components/menu` | 83.0 |
| [Menu.Separator](spark-ui-components-menu-separator.md) | `@spark-ui/components/menu` | 77.4 |
| [Menu.Submenu](spark-ui-components-menu-submenu.md) | `@spark-ui/components/menu` | 83.8 |
| [Menu.SubmenuTrigger](spark-ui-components-menu-submenutrigger.md) | `@spark-ui/components/menu` | 80.9 |
| [Menu.Trigger](spark-ui-components-menu-trigger.md) | `@spark-ui/components/menu` | 83.0 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title A11yMenu
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    A11yMenu: [0.93, 0.50] radius: 8, color: #1a7f37
    A11yRadioGroup: [0.82, 0.65]
    A11yAlertDialog: [0.61, 0.50]
    A11yBreadcrumb: [0.31, 0.90]
    A11yDropdown: [0.28, 0.90]
    A11yTabs: [0.28, 0.65]
    A11yFormField: [0.23, 0.65]
    A11yInputOTP: [0.10, 0.90]
    A11yDialog: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.19 | 1 | [A11yRadioGroup](spark-a11yradiogroup.md) |
| 0.21 | 1 | [A11yAlertDialog](spark-a11yalertdialog.md) |
| 0.23 | 1 | [A11yBreadcrumb](spark-a11ybreadcrumb.md) |
| 0.23 | 1 | [A11yDropdown](spark-a11ydropdown.md) |
| 0.23 | 1 | [A11yTabs](spark-a11ytabs.md) |
| 0.23 | 1 | [A11yFormField](spark-a11yformfield.md) |
| 0.24 | 1 | [A11yInputOTP](spark-a11yinputotp.md) |
| 0.24 | 1 | [A11yDialog](spark-a11ydialog.md) |
| 0.25 | 1 | [A11yCheckbox](spark-a11ycheckbox.md) |
| 0.25 | 1 | [A11yProgressTracker](spark-a11yprogresstracker.md) |
| 0.26 | 1 | [A11yCircularMeter](spark-a11ycircularmeter.md) |
| 0.26 | 1 | [A11ySelect](spark-a11yselect.md) |
| 0.26 | 1 | [A11yTextLink](spark-a11ytextlink.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dropdown-menu-page-page.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-context-menu-page-page.md) |
| 0.26 | 1 | [A11yMeter](spark-a11ymeter.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-accordion-page-page.md) |
| 0.27 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.27 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.27 | 1 | [A11yAccordion](spark-a11yaccordion.md) |
| 0.27 | 1 | [A11yButton](spark-a11ybutton.md) |
| 0.27 | 1 | [A11yPopover](spark-a11ypopover.md) |
| 0.28 | 1 | [A11yBadge](spark-a11ybadge.md) |
| 0.28 | 1 | [A11yDrawer](spark-a11ydrawer.md) |
| 0.28 | 1 | [A11yCollapsible](spark-a11ycollapsible.md) |
| 0.28 | 1 | [A11yTag](spark-a11ytag.md) |
| 0.28 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.28 | 1 | [A11yChip](spark-a11ychip.md) |
| 0.28 | 1 | [A11yCombobox](spark-a11ycombobox.md) |
| 0.28 | 1 | [A11yFileUpload](spark-a11yfileupload.md) |
| 0.28 | 1 | [A11yDivider](spark-a11ydivider.md) |
| 0.29 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.29 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.29 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.30 | 1 | [A11yInput](spark-a11yinput.md) |
| 0.30 | 1 | [A11yProgress](spark-a11yprogress.md) |
| 0.30 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.30 | 1 | [A11ySwitch](spark-a11yswitch.md) |
| 0.30 | 1 | [A11yRating](spark-a11yrating.md) |
| 0.30 | 1 | [A11yRatingDisplay](spark-a11yratingdisplay.md) |

## Where these numbers came from

- Source: `e2e/a11y/pages/Menu.tsx`
- Read on 2026-12-02
- Fingerprint `1349ffd8b741`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
