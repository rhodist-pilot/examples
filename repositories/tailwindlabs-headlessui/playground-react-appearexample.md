---
component: tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/appear.tsx:AppearExample
name: AppearExample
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
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog-built-in-transition.tsx:Home
  - leboncoin/spark-web#e2e/components/dropdown-within-dialog/index.tsx:DropdownWithinDialog
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combinations/tabs-in-dialog.tsx:App
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/combobox-virtual-with-empty-states.tsx:Home
  - ant-design/antd-token-previewer#es/ThemeEditor.js:ThemeEditor
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: c9937c8c03c5
---

# AppearExample

[← all components](../../README.md) · 51.6 · react · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title AppearExample
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["AppearExample"]{0.500, 1.000, 0.500, 0.000, 0.000, 0.778, 1.000, 0.742, 0.000, 0.375, 1.000}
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 20 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 23% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 123 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

35 elements, nested 6 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ div
│  ├─ Button            name "Toggle show"
│  └─ Button            name "Toggle lazy"
└─ div                  text from computed
   ├─ div
   │  ├─ span           name "Initial render"
   │  └─ div
   │     ├─ Transition  name "Appear: true, unmount: true"
   │     ├─ Transition
   │     │  └─ div      name "Appear: true, as="
   │     ├─ Transition  name "Appear: false, unmount: true"
   │     ├─ Transition
   │     │  └─ div      name "Appear: false, as="
   │     ├─ Transition  name "Appear: true, unmount: false"
   │     ├─ Transition
   │     │  └─ div      name "Appear: true, as="
   │     ├─ Transition  name "Appear: false, unmount: false"
   │     └─ Transition
   │        └─ div      name "Appear: false, as="
   └─ div               when lazy is true
      ├─ span           name "Not on the initial render"
      └─ div
         ├─ Transition  name "Appear: true, unmount: true"
         ├─ Transition
         │  └─ div      name "Appear: true, as="
         ├─ Transition  name "Appear: false, unmount: true"
         ├─ Transition
         │  └─ div      name "Appear: false, as="
         ├─ Transition  name "Appear: true, unmount: false"
         ├─ Transition
         │  └─ div      name "Appear: true, as="
         ├─ Transition  name "Appear: false, unmount: false"
         └─ Transition
            └─ div      name "Appear: false, as="
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Button** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **span** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (i) **Transition** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](playground-react-button.md) | `../../components/button` | 61.3 |
| [Transition](headlessui-react-transition.md) | `@headlessui/react` | 74.0 |

## How it compares

```mermaid
quadrantChart
    title AppearExample
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    AppearExample: [0.93, 0.50] radius: 8, color: #1a7f37
    Home · playground-react: [0.82, 0.50]
    DropdownWithinDialog: [0.71, 0.90]
    App · playground-react: [0.59, 0.50]
    Home · playground-react: [0.57, 0.41]
    ThemeEditor: [0.26, 0.82]
    App · playground-react: [0.23, 0.50]
    Page · repo/ssr-testing: [0.11, 0.77]
    TooltipDemoControlledTriggerId: [0.08, 0.87]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.15 | 1 | [Home · playground-react](playground-react-page-examples-dialog-dialog-built-in-transition-2d72fe8c-home.md) |
| 0.16 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.17 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.17 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.19 | 1 | [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) |
| 0.19 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.20 | 1 | [TooltipDemoControlledTriggerId](../huntabyte-bits-ui/docs-tooltipdemocontrolledtriggerid.md) |
| 0.21 | 2 | [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.21 | 1 | [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.22 | 1 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-virtualized-cded9e83-home.md) |
| 0.22 | 1 | [Home · playground-react](playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.22 | 1 | [ComboboxWithinDialog](../leboncoin-spark-web/spark-comboboxwithindialog.md) |
| 0.22 | 1 | [DialogDemo](../huntabyte-bits-ui/docs-dialogdemo.md) |
| 0.22 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.22 | 1 | [CollapsibleHiddenUntilFoundDemo](../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) |
| 0.23 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.23 | 1 | [A11yDrawer](../leboncoin-spark-web/spark-a11ydrawer.md) |
| 0.23 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.23 | 1 | [Example](playground-react-playgrounds-react-page-examples-dialog-scrollable-dialog-example.md) |
| 0.23 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-multiple-elements-home.md) |
| 0.23 | 1 | [A11yPopover](../leboncoin-spark-web/spark-a11ypopover.md) |
| 0.23 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.23 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.24 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.24 | 1 | [CardSound](../huntabyte-bits-ui/docs-cardsound.md) |
| 0.24 | 1 | [PopoverDemoHover](../huntabyte-bits-ui/docs-popoverdemohover.md) |
| 0.24 | 2 | [Home · playground-react](playground-react-react-page-examples-combobox-combobox-open-on-focus-1c87aa2d-home.md), [Home · playground-react](playground-react-page-examples-combobox-combobox-with-pure-tailwind-7d0de562-home.md) |
| 0.24 | 2 | [Home · playground-react](playground-react-playgrounds-react-page-examples-listbox-listbox-overlaps-home.md), [Home · playground-react](playground-react-page-examples-listbox-listbox-with-pure-tailwind-ba307042-home.md) |
| 0.24 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-combobox-countries-home.md) |
| 0.24 | 1 | [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.24 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.24 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.24 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.24 | 1 | [ExampleMenu](playground-react-examplemenu.md) |
| 0.25 | 2 | [DataAttrsValueContent](../huntabyte-bits-ui/docs-dataattrsvaluecontent.md), [PropsTypeContent](../huntabyte-bits-ui/docs-propstypecontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/react/page-examples/transitions/appear.tsx`
- Read on 2026-12-02
- Fingerprint `c9937c8c03c5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
