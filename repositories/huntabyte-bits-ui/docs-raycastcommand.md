---
component: huntabyte/bits-ui#docs/src/lib/components/examples/command/raycast/raycast-command.svelte:RaycastCommand
name: RaycastCommand
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 61.76
dimensions:
  accessibility: 1
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.7886
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 12
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - element-access
  - light-dependencies
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/both-apis.tsx:Example
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/component-examples/nested/hidden.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/transitions/component-examples/nested/unmount.tsx:Home
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combinations/tabs-in-dialog.tsx:App
  - tailwindlabs/headlessui#playgrounds/react/page-examples/dialog/dialog-with-shadow-children.tsx:App
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 60c8f539e687
---

# RaycastCommand

[← all components](../../README.md) · 61.8 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RaycastCommand
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["RaycastCommand"]{1.000, 1.000, 0.500, 0.000, 0.000, 0.789, 1.000, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 4 of 4 | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 79% |
| Code Quality | 0.08 | 70% | 7 of 7 | 100% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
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
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 13 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency weight | Performance | 58% | The component delivers little code from outside its own repository. | The component delivers 73.2 KB of code from outside its repository, most of it from runed, mode-watcher, svelte-toolbelt. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

45 elements, nested 9 deep: 1 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
└─ Command.Root
   ├─ div
   ├─ Command.Input
   ├─ hr
   ├─ Command.List
   │  └─ Command.Viewport
   │     ├─ Command.Empty              "No results found."
   │     ├─ Command.Group
   │     │  ├─ Command.GroupHeading    "Suggestions"
   │     │  └─ Command.GroupItems
   │     │     ├─ Item                 "Linear"
   │     │     │  └─ Logo
   │     │     │     └─ LinearIcon
   │     │     ├─ Item                 "Figma"
   │     │     │  └─ Logo
   │     │     │     └─ FigmaIcon
   │     │     ├─ Item                 "Slack"
   │     │     │  └─ Logo
   │     │     │     └─ SlackIcon
   │     │     ├─ Item                 "YouTube"
   │     │     │  └─ Logo
   │     │     │     └─ YouTubeIcon
   │     │     └─ Item                 "Raycast"
   │     │        └─ Logo
   │     │           └─ RaycastIcon
   │     └─ Command.Group
   │        ├─ Command.GroupHeading    "Commands"
   │        └─ Command.GroupItems
   │           ├─ Item                 "Clipboard History"
   │           │  └─ Logo
   │           │     └─ ClipboardIcon
   │           ├─ Item                 "Import Extension"
   │           │  └─ Logo
   │           │     └─ HammerIcon
   │           └─ Item                 "Manage Extensions"
   │              └─ Logo
   │                 └─ HammerIcon
   └─ div
      ├─ RaycastDarkIcon               when mode.current is 'dark'
      ├─ RaycastLightIcon              when mode.current is not 'dark'
      ├─ button                        name "Open Application"
      │  └─ kbd                        name "↵"
      ├─ hr
      └─ SubCommand
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **Command.Empty** — Text written directly into the component, not through translation.
- (i) **Command.GroupHeading** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Command.GroupHeading** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **Item** — Text written directly into the component, not through translation.
- (i) **button** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ClipboardIcon | `./icons/index.js` | _not audited_ |
| Command.Empty | `bits-ui` | _not audited_ |
| Command.Group | `bits-ui` | _not audited_ |
| Command.GroupHeading | `bits-ui` | _not audited_ |
| Command.GroupItems | `bits-ui` | _not audited_ |
| Command.Input | `bits-ui` | _not audited_ |
| Command.List | `bits-ui` | _not audited_ |
| Command.Root | `bits-ui` | _not audited_ |
| Command.Viewport | `bits-ui` | _not audited_ |
| FigmaIcon | `../icons/index.js` | _not audited_ |
| [HammerIcon](../haruaki07-phosphor-svelte/h/phosphor-svelte-hammericon.md) | `./icons/index.js` | 58.8 |
| Item | `./item.svelte` | _not audited_ |
| LinearIcon | `../icons/index.js` | _not audited_ |
| Logo | `../logo.svelte` | _not audited_ |
| RaycastDarkIcon | `./icons/index.js` | _not audited_ |
| RaycastIcon | `../icons/index.js` | _not audited_ |
| RaycastLightIcon | `./icons/index.js` | _not audited_ |
| SlackIcon | `../icons/index.js` | _not audited_ |
| [SubCommand](docs-subcommand.md) | `./sub-command.svelte` | 61.5 |
| YouTubeIcon | `../icons/index.js` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title RaycastCommand
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RaycastCommand: [0.93, 0.50] radius: 8, color: #1a7f37
    Example: [0.82, 0.42]
    Home · playground-react +1 tied: [0.78, 0.42]
    App · playground-react: [0.73, 0.10]
    App · playground-react: [0.72, 0.36]
    ComboboxWithinDialog: [0.47, 0.55]
    LinearCommand: [0.33, 0.35]
    Home · playground-react: [0.32, 0.38]
    DropdownWithinDialog: [0.08, 0.55]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.24 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |
| 0.24 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.24 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.24 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-dialog-dialog-with-shadow-children-9e28fb29-app.md) |
| 0.25 | 1 | [ComboboxWithinDialog](../leboncoin-spark-web/spark-comboboxwithindialog.md) |
| 0.26 | 1 | [LinearCommand](docs-linearcommand.md) |
| 0.26 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-peek-a-boo-2a786153-home.md) |
| 0.26 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |
| 0.27 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.27 | 1 | [DropdownMenuMultipleTest](../sveltejs-kit/tests-dropdownmenumultipletest.md) |
| 0.27 | 1 | [ConditionalPortal](../rhodist-pilot-primitives/repo-ssr-testing-conditionalportal.md) |
| 0.27 | 1 | [PropCopy](docs-propcopy.md) |
| 0.27 | 1 | [AppearExample](../tailwindlabs-headlessui/playground-react-appearexample.md) |
| 0.27 | 1 | [TooltipScrollContainerTest](../sveltejs-kit/tests-tooltipscrollcontainertest.md) |
| 0.28 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.28 | 1 | [DropdownMenuDemo](docs-dropdownmenudemo.md) |
| 0.28 | 1 | [ContextMenuDemo](docs-contextmenudemo.md) |
| 0.28 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.28 | 1 | [TabsDemo](docs-tabsdemo.md) |
| 0.28 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-slot-page-page.md) |
| 0.28 | 2 | [Error · next](../vercel-next-js/next-error.md), [Error · next](../vercel-next-js/next-error.md) |
| 0.29 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.29 | 1 | [TooltipDemoControlledTriggerId](docs-tooltipdemocontrolledtriggerid.md) |
| 0.29 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-sibling-dialogs-app.md) |
| 0.29 | 1 | [Popover](../tailwindlabs-headlessui/playground-vue-popover.md) |
| 0.29 | 1 | [App · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-dialog-dialog-scroll-issue-app.md) |
| 0.29 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-popover-popover-home.md) |
| 0.29 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.29 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-one-time-password-field-page-page.md) |
| 0.30 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-rsc-page-page.md) |
| 0.30 | 1 | [VercelCommand](docs-vercelcommand.md) |
| 0.30 | 1 | [TooltipDemoCustomAnchor](docs-tooltipdemocustomanchor.md) |
| 0.30 | 1 | [DropdownWithAdjacentButtons](../leboncoin-spark-web/spark-dropdownwithadjacentbuttons.md) |
| 0.30 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/examples/command/raycast/raycast-command.svelte`
- Read on 2026-12-02
- Fingerprint `60c8f539e687`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
