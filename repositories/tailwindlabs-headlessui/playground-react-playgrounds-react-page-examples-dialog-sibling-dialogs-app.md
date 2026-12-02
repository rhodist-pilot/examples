---
component: tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/sibling-dialogs.tsx:App
name: App
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 51.58
dimensions:
  accessibility: 0.5
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 0.7417
  documentation: 0
  i18n: 0
  performance: 0.7778
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 14
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - few-runtime-dependencies
  - keyboard-operability
  - small-dependency-tree
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - leboncoin/spark-web#e2e/components/dropdown-with-adjacent-buttons/index.tsx:DropdownWithAdjacentButtons
  - leboncoin/spark-web#e2e/components/dropdown-within-dialog/index.tsx:DropdownWithinDialog
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combinations/tabs-in-dialog.tsx:App
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/appear.tsx:AppearExample
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog-with-shadow-children.tsx:App
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 305db5adbec6
---

# App

[← all components](../../README.md) · 51.6 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title App
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["App"]{0.500, 1.000, 0.500, 0.000, 0.000, 0.778, 1.000, 0.742, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 3 · 1 could not be checked | 78% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 74% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 15 runtime dependencies against a threshold of 3. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 18 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 23% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 123 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

30 elements, nested 6 deep: 9 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ Button                name "Toggle Dialog"
├─ MyDialog
│  ├─ div                name "My Edit dialog"
│  ├─ div
│  │  └─ Menu
│  │     ├─ MenuButton   name "Menu button"
│  │     └─ MenuItems
│  │        ├─ MenuItem  name "Item A"
│  │        ├─ MenuItem  name "Item B"
│  │        └─ MenuItem  name "Delete"
│  └─ div
│     ├─ Button          name "Delete"
│     └─ Button          name "Close"
├─ MyDialog
│  ├─ div                name "My Delete Dialog"
│  ├─ div                name "..."
│  └─ div
│     ├─ Button          name "Confirm"
│     └─ Button          name "Close"
├─ MyDialog
│  ├─ div                name "Are you sure??"
│  ├─ div                name "If confirmed, this dialog will close."
│  └─ div
│     ├─ Button          name "CONFIRM"
│     └─ Button          name "Close"
└─ MyDialog
   ├─ div                name "SUCCESSFULLY DELETED"
   └─ div
      └─ Button          name "Close"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **MenuButton** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (!) **MenuItem** — Responds to pointer input but not to the keyboard.
- (i) **MenuItem** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](playground-react-button.md) | `../../components/button` | 61.3 |
| [Menu](headlessui-react-menu.md) | `@headlessui/react` | 72.8 |
| [MenuButton](headlessui-vue-menubutton.md) | `@headlessui/react` | 83.8 |
| [MenuItem](headlessui-react-menuitem.md) | `@headlessui/react` | 72.8 |
| [MenuItems](headlessui-react-menuitems.md) | `@headlessui/react` | 72.8 |
| MyDialog | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    App · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownWithAdjacentButtons: [0.82, 0.90]
    DropdownWithinDialog: [0.77, 0.88]
    App · playground-react: [0.62, 0.50]
    AppearExample: [0.47, 0.50]
    App · playground-react: [0.34, 0.72]
    ComboboxWithinDialog: [0.22, 0.88]
    Page · repo/ssr-testing: [0.22, 0.29]
    Home · playground-react: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.16 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.18 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.19 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.21 | 1 | [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.22 | 1 | [ComboboxWithinDialog](../leboncoin-spark-web/spark-comboboxwithindialog.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-roving-focus-group-page-page.md) |
| 0.24 | 1 | [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.24 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.24 | 2 | [Home · playground-react](playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.25 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) |
| 0.25 | 2 | [DialogForm](../leboncoin-spark-web/spark-dialogform.md), [DrawerForm](../leboncoin-spark-web/spark-drawerform.md) |
| 0.26 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.26 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.26 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.26 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.26 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.27 | 1 | [Popover](playground-vue-popover.md) |
| 0.27 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.27 | 1 | [A11yAlertDialog](../leboncoin-spark-web/spark-a11yalertdialog.md) |
| 0.27 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.27 | 1 | [Home · playground-react](playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |
| 0.27 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.27 | 2 | [OneSlidePerMove](../leboncoin-spark-web/spark-oneslidepermove.md), [TwoSlidesPerPage](../leboncoin-spark-web/spark-twoslidesperpage.md) |
| 0.27 | 1 | [FocusTrap](playground-vue-focustrap.md) |
| 0.28 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.28 | 1 | [Example](playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.28 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-dialog-dialog-home.md) |
| 0.29 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.29 | 1 | [TooltipTriggerDetachTest](../sveltejs-kit/tests-tooltiptriggerdetachtest.md) |
| 0.29 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.29 | 1 | [PropCopy](../huntabyte-bits-ui/docs-propcopy.md) |
| 0.29 | 1 | [RaycastCommand](../huntabyte-bits-ui/docs-raycastcommand.md) |
| 0.29 | 1 | [A11yButton](../leboncoin-spark-web/spark-a11ybutton.md) |
| 0.29 | 1 | [DialogFocusIssue](playground-react-dialogfocusissue.md) |
| 0.29 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/react/page-examples/dialog/sibling-dialogs.tsx`
- Read on 2026-12-02
- Fingerprint `305db5adbec6`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
