---
component: huntabyte/bits-ui#docs/src/lib/components/demos/context-menu-demo.svelte:ContextMenuDemo
name: ContextMenuDemo
repository: huntabyte/bits-ui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 57.34
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.9375
  composition: 0.375
  dependencies: 1
  documentation: 0
  i18n: 0
  performance: 0.9347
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
  - import-hygiene
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - huntabyte/bits-ui#docs/src/lib/components/demos/dropdown-menu-demo.svelte:DropdownMenuDemo
  - rhodist-pilot/primitives#apps/ssr-testing/app/radio-group/page.tsx:Page
  - huntabyte/bits-ui#docs/src/lib/components/demos/tooltip-demo-tether.svelte:TooltipDemoTether
  - tailwindlabs/headlessui#playgrounds/react/page-examples/combinations/tabs-in-dialog.tsx:App
  - huntabyte/bits-ui#docs/src/lib/components/demos/alert-dialog-demo.svelte:AlertDialogDemo
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b82a0689a539
---

# ContextMenuDemo

[← all components](../../README.md) · 57.3 · svelte · huntabyte/bits-ui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ContextMenuDemo
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["ContextMenuDemo"]{1.000, 0.500, 0.000, 0.000, 0.935, 0.938, 1.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 2 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 2 · 2 could not be checked | 93% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 1 of 3 | 38%, below threshold |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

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
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 16 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 5 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).

## What it renders

35 elements, nested 7 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ContextMenu.Root
├─ ContextMenu.Trigger
│  └─ div                           name "Right click me"
│     └─ MouseSimple
└─ ContextMenu.Portal
   └─ ContextMenu.Content
      ├─ ContextMenu.Item
      │  ├─ div                     name "Edit"
      │  │  └─ PencilSimpleLine
      │  └─ div
      │     ├─ kbd                  name "⌘"
      │     └─ kbd                  name "E"
      ├─ ContextMenu.Sub
      │  ├─ ContextMenu.SubTrigger
      │  │  ├─ div                  name "Add"
      │  │  │  └─ PlusCircle
      │  │  └─ div
      │  │     ├─ kbd               name "⌘"
      │  │     └─ kbd               name "N"
      │  └─ ContextMenu.SubContent
      │     ├─ ContextMenu.Item     "Header"
      │     ├─ ContextMenu.Item     "Paragraph"
      │     ├─ ContextMenu.Item     "Codeblock"
      │     ├─ ContextMenu.Item     "List"
      │     └─ ContextMenu.Item     "Task"
      ├─ ContextMenu.Item
      │  ├─ div                     name "Duplicate"
      │  │  └─ CopySimple
      │  └─ div
      │     ├─ kbd                  name "⌘"
      │     └─ kbd                  name "D"
      ├─ ContextMenu.Separator
      └─ ContextMenu.Item
         └─ div                     name "Delete"
            └─ Trash
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **div** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **ContextMenu.Item** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.
- (~) **kbd** — Rhodist could not tell what kind of element \<kbd> is.
- (i) **kbd** — Text written directly into the component, not through translation.
- (i) **div** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ContextMenu.Content | `bits-ui` | _not audited_ |
| ContextMenu.Item | `bits-ui` | _not audited_ |
| ContextMenu.Portal | `bits-ui` | _not audited_ |
| ContextMenu.Root | `bits-ui` | _not audited_ |
| ContextMenu.Separator | `bits-ui` | _not audited_ |
| ContextMenu.Sub | `bits-ui` | _not audited_ |
| ContextMenu.SubContent | `bits-ui` | _not audited_ |
| ContextMenu.SubTrigger | `bits-ui` | _not audited_ |
| ContextMenu.Trigger | `bits-ui` | _not audited_ |
| [CopySimple](../haruaki07-phosphor-svelte/c/phosphor-svelte-copysimple.md) | `phosphor-svelte/lib/CopySimple` | 58.8 |
| [MouseSimple](../haruaki07-phosphor-svelte/m/phosphor-svelte-mousesimple.md) | `phosphor-svelte/lib/MouseSimple` | 58.8 |
| [PencilSimpleLine](../haruaki07-phosphor-svelte/p/phosphor-svelte-pencilsimpleline.md) | `phosphor-svelte/lib/PencilSimpleLine` | 58.8 |
| [PlusCircle](../haruaki07-phosphor-svelte/p/phosphor-svelte-pluscircle.md) | `phosphor-svelte/lib/PlusCircle` | 58.8 |
| [Trash](../haruaki07-phosphor-svelte/t/phosphor-svelte-trash.md) | `phosphor-svelte/lib/Trash` | 58.8 |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ContextMenuDemo
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ContextMenuDemo: [0.93, 0.50] radius: 8, color: #1a7f37
    DropdownMenuDemo: [0.82, 0.47]
    Page · repo/ssr-testing: [0.18, 0.56]
    TooltipDemoTether: [0.17, 0.57]
    App: [0.15, 0.10]
    AlertDialogDemo: [0.13, 0.57]
    Page · repo/ssr-testing: [0.13, 0.52]
    Page · repo/ssr-testing: [0.09, 0.52]
    Page · repo/ssr-testing: [0.08, 0.54]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [DropdownMenuDemo](docs-dropdownmenudemo.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.16 | 1 | [TooltipDemoTether](docs-tooltipdemotether.md) |
| 0.16 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combinations-tabs-in-dialog-app.md) |
| 0.17 | 1 | [AlertDialogDemo](docs-alertdialogdemo.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-select-page-page.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.18 | 1 | [PopoverDemoHover](docs-popoverdemohover.md) |
| 0.18 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.18 | 1 | [DataAttrsValueContentMobile](docs-dataattrsvaluecontentmobile.md) |
| 0.19 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.19 | 1 | [DialogDemoNested](docs-dialogdemonested.md) |
| 0.19 | 3 | [RadioGroupDemo](docs-radiogroupdemo.md), [RadioGroupDemoDisabled](docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](docs-radiogroupdemoreadonly.md) |
| 0.19 | 1 | [A11yDropdown](../leboncoin-spark-web/spark-a11ydropdown.md) |
| 0.20 | 1 | [A11yFormField](../leboncoin-spark-web/spark-a11yformfield.md) |
| 0.20 | 1 | [Home](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-disclosure-disclosure-home.md) |
| 0.20 | 1 | [CollapsibleDemo](docs-collapsibledemo.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.20 | 1 | [DialogTooltipTest](../sveltejs-kit/tests-dialogtooltiptest.md) |
| 0.20 | 2 | [AvatarDemoLinkPreview](docs-avatardemolinkpreview.md), [LinkPreviewDemo](docs-linkpreviewdemo.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-toast-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-tooltip-page-page.md) |
| 0.21 | 1 | [AccordionNestedTest](../sveltejs-kit/tests-accordionnestedtest.md) |
| 0.21 | 1 | [CssVarsDetailsMobile](docs-cssvarsdetailsmobile.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-dropdown-menu-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.21 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-context-menu-page-page.md) |
| 0.21 | 1 | [A11yCheckbox](../leboncoin-spark-web/spark-a11ycheckbox.md) |
| 0.21 | 1 | [A11yProgressTracker](../leboncoin-spark-web/spark-a11yprogresstracker.md) |
| 0.21 | 1 | [RootLayout](../tailwindlabs-headlessui/playground-react-rootlayout.md) |
| 0.22 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.22 | 1 | [PropsTypeContentMobile](docs-propstypecontentmobile.md) |
| 0.22 | 1 | [LinkPreviewDemoTransition](docs-linkpreviewdemotransition.md) |
| 0.22 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.22 | 1 | [MenubarDemo](docs-menubardemo.md) |
| 0.22 | 1 | [DropdownWithinDialog](../leboncoin-spark-web/spark-dropdownwithindialog.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `docs/src/lib/components/demos/context-menu-demo.svelte`
- Read on 2026-12-02
- Fingerprint `b82a0689a539`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
