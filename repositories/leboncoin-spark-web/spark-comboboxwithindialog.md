---
component: leboncoin/spark-web#e2e/components/combobox-within-dialog/index.tsx:ComboboxWithinDialog
name: ComboboxWithinDialog
repository: leboncoin/spark-web
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 61.17
dimensions:
  accessibility: 0.75
  api-design: 0.5
  code-quality: 0.9167
  composition: 0.375
  dependencies: 0.2972
  documentation: 0.1
  i18n: 0.0909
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
  - leboncoin/spark-web#e2e/components/dropdown-within-dialog/index.tsx:DropdownWithinDialog
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combinations/tabs-in-dialog.tsx:App
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/appear.tsx:AppearExample
  - leboncoin/spark-web#e2e/a11y/pages/Select.tsx:A11ySelect
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/sibling-dialogs.tsx:App
contract: 0.1.0
ir: 0.25.0
rhodist: source-10e23495b988
fingerprint: cc179a0210a6
---

# ComboboxWithinDialog

[← all components](../../README.md) · 61.2 · react · leboncoin/spark-web

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ComboboxWithinDialog
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["ComboboxWithinDialog"]{0.750, 1.000, 0.500, 0.100, 0.769, 0.429, 0.917, 0.297, 0.091, 0.375, 1.000}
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
| Dependencies | 0.07 | 70% | 1 of 2 · 1 could not be checked | 30%, below threshold |
| Internationalization | 0.04 | 50% | 0 of 1 | 9%, below threshold |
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
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Translatable text | Internationalization | 9% | Every piece of text the component shows can be translated. | Wrap the 10 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Runtime dependencies | Performance | 43% | The component depends on few packages at run time. | The component declares 7 runtime dependencies against a threshold of 3. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 4 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 12% | The component delivers 729.0 KB of code from outside its repository, most of it from @base-ui/react, downshift, @base-ui/utils. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

28 elements, nested 10 deep: 2 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Dialog
   ├─ Dialog.Trigger
   │  └─ Button                               name "Create account"
   └─ Dialog.Portal
      ├─ Dialog.Overlay
      └─ Dialog.Content
         ├─ Dialog.Header
         │  └─ Dialog.Title                   name "Create account"
         ├─ Dialog.Body
         │  ├─ FormField
         │  │  ├─ FormField.Label             name "books"
         │  │  └─ Combobox
         │  │     ├─ Combobox.Trigger
         │  │     │  ├─ Combobox.Input        name "Book"  ·  aria-label="Book"
         │  │     │  ├─ Combobox.ClearButton  name "Clear input"  ·  aria-label="Clear input"
         │  │     │  └─ Combobox.Disclosure
         │  │     └─ Combobox.Popover
         │  │        └─ Combobox.Items
         │  │           ├─ Combobox.Empty     name "No results found"
         │  │           ├─ Combobox.Item      name "To Kill a Mockingbird"
         │  │           ├─ Combobox.Item      name "War and Peace"
         │  │           ├─ Combobox.Item      name "The Idiot"
         │  │           ├─ Combobox.Item      name "A Picture of Dorian Gray"
         │  │           ├─ Combobox.Item      name "1984"
         │  │           └─ Combobox.Item      name "Pride and Prejudice"
         │  └─ Button                         text from prop
         └─ Dialog.CloseButton                name "Close dialog"  ·  aria-label="Close dialog"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Dialog.Title** — Text written directly into the component, not through translation.
- (i) **FormField.Label** — Text written directly into the component, not through translation.
- (i) **Combobox.Empty** — Text written directly into the component, not through translation.
- (i) **Combobox.Item** — Text written directly into the component, not through translation.
- (i) **Combobox.Item** — Text written directly into the component, not through translation.
- (i) **Combobox.Item** — Text written directly into the component, not through translation.
- (i) **Combobox.Item** — Text written directly into the component, not through translation.
- (i) **Combobox.Item** — Text written directly into the component, not through translation.
- (i) **Combobox.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| Button | `@spark-ui/components/button` | _not audited_ |
| Combobox | `@spark-ui/components/combobox` | _not audited_ |
| [Combobox.ClearButton](spark-ui-components-combobox-clearbutton.md) | `@spark-ui/components/combobox` | 77.0 |
| [Combobox.Disclosure](spark-ui-components-combobox-disclosure.md) | `@spark-ui/components/combobox` | 76.0 |
| [Combobox.Empty](spark-ui-components-combobox-empty.md) | `@spark-ui/components/combobox` | 76.0 |
| [Combobox.Input](spark-ui-components-combobox-input.md) | `@spark-ui/components/combobox` | 78.0 |
| [Combobox.Item](spark-ui-components-combobox-item.md) | `@spark-ui/components/combobox` | 75.2 |
| [Combobox.Items](spark-ui-components-combobox-items.md) | `@spark-ui/components/combobox` | 73.7 |
| [Combobox.Popover](spark-ui-components-combobox-popover.md) | `@spark-ui/components/combobox` | 75.1 |
| [Combobox.Trigger](spark-ui-components-combobox-trigger.md) | `@spark-ui/components/combobox` | 68.7 |
| Dialog | `@spark-ui/components/dialog` | _not audited_ |
| [Dialog.Body](spark-ui-components-dialog-body.md) | `@spark-ui/components/dialog` | 76.6 |
| [Dialog.CloseButton](spark-ui-components-dialog-closebutton.md) | `@spark-ui/components/dialog` | 79.4 |
| [Dialog.Content](spark-ui-components-dialog-content.md) | `@spark-ui/components/dialog` | 80.4 |
| [Dialog.Header](spark-ui-components-dialog-header.md) | `@spark-ui/components/dialog` | 75.5 |
| [Dialog.Overlay](spark-ui-components-dialog-overlay.md) | `@spark-ui/components/dialog` | 72.6 |
| [Dialog.Portal](spark-ui-components-dialog-portal.md) | `@spark-ui/components/dialog` | 65.5 |
| [Dialog.Title](spark-ui-components-dialog-title.md) | `@spark-ui/components/dialog` | 72.6 |
| [Dialog.Trigger](spark-ui-components-dialog-trigger.md) | `@spark-ui/components/dialog` | 79.1 |
| FormField | `@spark-ui/components/form-field` | _not audited_ |
| [FormField.Label](spark-ui-components-formfield-label.md) | `@spark-ui/components/form-field` | 78.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ComboboxWithinDialog
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ComboboxWithinDialog: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownWithinDialog: [0.82, 0.50]
    App · playground-react: [0.39, 0.10]
    AppearExample: [0.28, 0.10]
    A11ySelect: [0.28, 0.26]
    App · playground-react: [0.27, 0.10]
    DropdownWithAdjacentButtons: [0.17, 0.52]
    App · playground-react: [0.12, 0.30]
    RaycastCommand: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [DropdownWithinDialog](spark-dropdownwithindialog.md) |
| 0.20 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.22 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.22 | 1 | [A11ySelect](spark-a11yselect.md) |
| 0.22 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) |
| 0.24 | 1 | [DropdownWithAdjacentButtons](spark-dropdownwithadjacentbuttons.md) |
| 0.25 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.25 | 1 | [RaycastCommand](../huntabyte-bits-ui/docs-raycastcommand.md) |
| 0.26 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.27 | 1 | [LinearCommand](../huntabyte-bits-ui/docs-linearcommand.md) |
| 0.27 | 2 | [OneSlidePerMove](spark-oneslidepermove.md), [TwoSlidesPerPage](spark-twoslidesperpage.md) |
| 0.27 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.27 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.27 | 1 | [A11yCombobox](spark-a11ycombobox.md) |
| 0.27 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.27 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.29 | 1 | [A11yInput](spark-a11yinput.md) |
| 0.29 | 1 | [A11yPopover](spark-a11ypopover.md) |
| 0.29 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) |
| 0.29 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.29 | 1 | [A11yProgressTracker](spark-a11yprogresstracker.md) |
| 0.29 | 1 | [A11yCircularMeter](spark-a11ycircularmeter.md) |
| 0.29 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |
| 0.30 | 1 | [A11yDropdown](spark-a11ydropdown.md) |
| 0.30 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.30 | 1 | [A11yAlertDialog](spark-a11yalertdialog.md) |
| 0.30 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.30 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.30 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.30 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.30 | 1 | [A11yMeter](spark-a11ymeter.md) |
| 0.30 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.30 | 1 | [VercelCommand](../huntabyte-bits-ui/docs-vercelcommand.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `e2e/components/combobox-within-dialog/index.tsx`
- Read on 2026-12-02
- Fingerprint `cc179a0210a6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
