---
component: tailwindlabs/headlessui#playgrounds/react/page-examples/combinations/tabs-in-dialog.tsx:App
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
  - leboncoin/spark-web#e2e/components/dropdown-within-dialog/index.tsx:DropdownWithinDialog
  - tailwindlabs/headlessui#playgrounds/react/page-examples/disclosure/disclosure.tsx:Home
  - rhodist-pilot/primitives#apps/ssr-testing/app/select/page.tsx:Page
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/command-palette-with-groups.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combobox/command-palette.tsx:Home
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 68306dee12b7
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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 7 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 23% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 123 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

15 elements, nested 7 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ Button                    name "Open dialog"
└─ Dialog
   ├─ div
   └─ Dialog.Panel
      └─ div
         └─ Tab.Group
            ├─ Tab.List
            │  ├─ Tab        name "Tab 1"
            │  ├─ Tab        name "Tab 2"
            │  └─ Tab        name "Tab 3"
            └─ Tab.Panels
               ├─ Tab.Panel  name "Panel 1"
               ├─ Tab.Panel  name "Panel 2"
               └─ Tab.Panel  name "Panel 3"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Button** — Text written directly into the component, not through translation.
- (i) **Tab** — Text written directly into the component, not through translation.
- (i) **Tab** — Text written directly into the component, not through translation.
- (i) **Tab** — Text written directly into the component, not through translation.
- (i) **Tab.Panel** — Text written directly into the component, not through translation.
- (i) **Tab.Panel** — Text written directly into the component, not through translation.
- (i) **Tab.Panel** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Button](playground-react-button.md) | `../../components/button` | 61.3 |
| [Dialog](headlessui-react-dialog.md) | `@headlessui/react` | 73.4 |
| Dialog.Panel | `@headlessui/react` | _not audited_ |
| Tab | `@headlessui/react` | _not audited_ |
| Tab.Group | `@headlessui/react` | _not audited_ |
| Tab.List | `@headlessui/react` | _not audited_ |
| Tab.Panel | `@headlessui/react` | _not audited_ |
| Tab.Panels | `@headlessui/react` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title App
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    App · playground-react: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownWithinDialog: [0.82, 0.90]
    Home · playground-react: [0.71, 0.61]
    Page · repo/ssr-testing: [0.35, 0.71]
    Home · playground-react +1 tied: [0.33, 0.47]
    ContextMenuDemo: [0.31, 0.70]
    DropdownMenuDemo: [0.31, 0.69]
    AppearExample: [0.24, 0.50]
    App · playground-react: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.13 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.14 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.16 | 2 | [Home · playground-react](playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.16 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.16 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.17 | 1 | [AppearExample](playground-react-appearexample.md) |
| 0.18 | 1 | [App · playground-react](playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) |
| 0.18 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.18 | 1 | [TooltipDemoCustomAnchor](../huntabyte-bits-ui/docs-tooltipdemocustomanchor.md) |
| 0.18 | 1 | [App · playground-react](playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.18 | 1 | [TailwindIndicator](../huntabyte-bits-ui/docs-tailwindindicator.md) |
| 0.19 | 1 | [Disclosure](playground-vue-disclosure.md) |
| 0.19 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.19 | 1 | [Shell](playground-react-shell.md) |
| 0.20 | 1 | [ComboboxWithinDialog](../leboncoin-spark-web/spark-comboboxwithindialog.md) |
| 0.20 | 1 | [Home · playground-react](playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |
| 0.20 | 1 | [RawPurePanel](../ant-design-ant-design/antd-rawpurepanel.md) |
| 0.20 | 1 | [Index](playground-react-index.md) |
| 0.20 | 1 | [Example](playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.21 | 1 | [BitsConfigDirInheritTest](../sveltejs-kit/tests-bitsconfigdirinherittest.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.21 | 1 | [Home · playground-react](playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.21 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.21 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.21 | 1 | [LinearCommand](../huntabyte-bits-ui/docs-linearcommand.md) |
| 0.21 | 1 | [CollapsibleHiddenUntilFoundDemo](../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) |
| 0.21 | 1 | [PurePanel](../ant-design-ant-design/antd-components-tooltip-purepanel-purepanel.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.22 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.22 | 1 | [CardSound](../huntabyte-bits-ui/docs-cardsound.md) |
| 0.22 | 1 | [TooltipDemoTether](../huntabyte-bits-ui/docs-tooltipdemotether.md) |
| 0.22 | 1 | [BitsConfigTest](../sveltejs-kit/tests-bitsconfigtest.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.22 | 1 | [ToggleDemo](../huntabyte-bits-ui/docs-toggledemo.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/react/page-examples/combinations/tabs-in-dialog.tsx`
- Read on 2026-12-02
- Fingerprint `68306dee12b7`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
