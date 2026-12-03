---
component: rhodist-pilot/primitives#apps/ssr-testing/app/dropdown-menu/page.tsx:Page
name: Page
repository: rhodist-pilot/primitives
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 53.05
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 1
  composition: 0.375
  dependencies: 0.5
  documentation: 0
  i18n: 0
  performance: 0.8571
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
  - no-known-vulnerabilities
  - state-coverage
  - style-overrides
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - rhodist-pilot/primitives#apps/ssr-testing/app/context-menu/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/alert-dialog/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/menubar/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/radio-group/page.tsx:Page
  - rhodist-pilot/primitives#apps/ssr-testing/app/dialog/page.tsx:Page
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: e99fae47c74a
---

# Page

[← all components](../../README.md) · 53.0 · react · rhodist-pilot/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Page
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Page"]{1.000, 0.500, 0.000, 0.000, 0.857, 1.000, 0.500, 0.000, 0.375, 1.000}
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
| Performance | 0.05 | 60% | 1 of 1 | 86% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 2 of 3 · 1 could not be checked | 50%, below threshold |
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
| Known vulnerabilities | Dependencies | 0% | The component's dependencies carry no known vulnerabilities. | Update or replace the dependencies carrying known vulnerabilities, critical ones first: next 16.2.11 (critical, GHSA-2464-fhr4-w9xw, fixed in 16.4.1); next 16.2.11 (critical, GHSA-2xp9-vwfh-vxw4, fixed in 16.3.3); next 16.2.11 (critical, GHSA-673q-mjm6-r5xr, fixed in 16.4.1); and 13 more. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 6 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Dependency weight | Performance | 43% | The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

11 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
DropdownMenu.Root
├─ DropdownMenu.Trigger          name "Open"
└─ DropdownMenu.Portal
   └─ DropdownMenu.Content
      ├─ DropdownMenu.Item       name "Undo"
      ├─ DropdownMenu.Item       name "Redo"
      ├─ DropdownMenu.Separator
      ├─ DropdownMenu.Item       name "Cut"
      ├─ DropdownMenu.Item       name "Copy"
      ├─ DropdownMenu.Item       name "Paste"
      └─ DropdownMenu.Arrow
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (i) **DropdownMenu.Trigger** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Item** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Item** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Item** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Item** — Text written directly into the component, not through translation.
- (i) **DropdownMenu.Item** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| DropdownMenu.Arrow | `radix-ui` | _not audited_ |
| DropdownMenu.Content | `radix-ui` | _not audited_ |
| DropdownMenu.Item | `radix-ui` | _not audited_ |
| DropdownMenu.Portal | `radix-ui` | _not audited_ |
| DropdownMenu.Root | `radix-ui` | _not audited_ |
| DropdownMenu.Separator | `radix-ui` | _not audited_ |
| DropdownMenu.Trigger | `radix-ui` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Page
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Page · repo/ssr-testing: [0.93, 0.50] radius: 8, color: #1a7f37
    Page · repo/ssr-testing: [0.82, 0.50]
    Page · repo/ssr-testing: [0.17, 0.50]
    Page · repo/ssr-testing: [0.16, 0.50]
    Page · repo/ssr-testing: [0.15, 0.50]
    Page · repo/ssr-testing: [0.13, 0.50]
    Page · repo/ssr-testing: [0.12, 0.90]
    Page · repo/ssr-testing: [0.09, 0.50]
    Page · repo/ssr-testing: [0.08, 0.50]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.01 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-context-menu-page-page.md) |
| 0.12 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-alert-dialog-page-page.md) |
| 0.13 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-menubar-page-page.md) |
| 0.13 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-radio-group-page-page.md) |
| 0.13 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-dialog-page-page.md) |
| 0.13 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-tabs-page-page.md) |
| 0.14 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toast-page-page.md) |
| 0.14 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-navigation-menu-page-page.md) |
| 0.15 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-form-page-page.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-accordion-page-page.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-popover-page-page.md) |
| 0.16 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-tooltip-page-page.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-hover-card-page-page.md) |
| 0.17 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toolbar-page-page.md) |
| 0.19 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-collapsible-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-toggle-group-page-page.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-checkbox-page-page.md) |
| 0.20 | 1 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-avatar-page-page.md) |
| 0.21 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-progress-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-switch-page-page.md) |
| 0.21 | 1 | [ContextMenuDemo](../huntabyte-bits-ui/docs-contextmenudemo.md) |
| 0.21 | 1 | [DropdownMenuDemo](../huntabyte-bits-ui/docs-dropdownmenudemo.md) |
| 0.21 | 2 | [DialogForm](../leboncoin-spark-web/spark-dialogform.md), [DrawerForm](../leboncoin-spark-web/spark-drawerform.md) |
| 0.23 | 1 | [Toast](../leboncoin-spark-web/spark-ui-components-toast.md) |
| 0.23 | 1 | [TabsNestedTest](../sveltejs-kit/tests-tabsnestedtest.md) |
| 0.23 | 2 | [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-label-page-page.md), [Page · @repo/ssr-testing](repo-ssr-testing-apps-ssr-testing-app-separator-page-page.md) |
| 0.23 | 1 | [AlertDialogDemo](../huntabyte-bits-ui/docs-alertdialogdemo.md) |
| 0.23 | 1 | [MenubarNestedTest](../sveltejs-kit/tests-menubarnestedtest.md) |
| 0.23 | 1 | [DumiDemo](../umijs-dumi/dumi-dumidemo.md) |
| 0.23 | 1 | [SwitchGroup](../tailwindlabs-headlessui/headlessui-react-switchgroup.md) |
| 0.23 | 3 | [RadioGroupDemo](../huntabyte-bits-ui/docs-radiogroupdemo.md), [RadioGroupDemoDisabled](../huntabyte-bits-ui/docs-radiogroupdemodisabled.md), [RadioGroupDemoReadonly](../huntabyte-bits-ui/docs-radiogroupdemoreadonly.md) |
| 0.23 | 4 | [PopoverMultipleTriggersTest](../sveltejs-kit/tests-popovermultipletriggerstest.md), [RadioGroupNestedTest](../sveltejs-kit/tests-radiogroupnestedtest.md), [ToggleGroupNestedTest](../sveltejs-kit/tests-togglegroupnestedtest.md), [ToolbarNestedTest](../sveltejs-kit/tests-toolbarnestedtest.md) |
| 0.23 | 1 | [A11yRadioGroup](../leboncoin-spark-web/spark-a11yradiogroup.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `apps/ssr-testing/app/dropdown-menu/page.tsx`
- Read on 2026-12-02
- Fingerprint `e99fae47c74a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
