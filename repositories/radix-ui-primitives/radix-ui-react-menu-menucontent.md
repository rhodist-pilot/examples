---
component: radix-ui/primitives#packages/react/menu/src/menu.tsx:MenuContent
name: MenuContent
repository: radix-ui/primitives
origin: written
owner: null
ownerSource: null
version: 2.2.1
score: 54.35
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.7263
  composition: 0.375
  dependencies: 1
  documentation: 0.0714
  i18n: 0
  performance: 0.6014
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 17
failing:
  - component-description
  - composed-content
  - edge-case-coverage
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - light-dependencies
  - null-tolerance
  - simple-functions
  - small-bundle
  - small-files
  - ssr-compatibility
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/field/field.tsx:Field
  - radix-ui/primitives#packages/react/one-time-password-field/src/one-time-password-field.tsx:OneTimePasswordFieldInput
  - radix-ui/primitives#packages/react/toolbar/src/toolbar.tsx:ToolbarToggleItem
  - tailwindlabs/headlessui#packages/@headlessui-react/src/components/fieldset/fieldset.tsx:Fieldset
  - radix-ui/primitives#packages/react/hover-card/src/hover-card.tsx:HoverCardContent
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: cede7fd06da5
---

# MenuContent

[← all components](../../README.md) · 54.4 · react · radix-ui/primitives

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title MenuContent
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["MenuContent"]{1.000, 0.800, 0.071, 0.000, 0.601, 0.726, 1.000, 0.000, 0.000, 0.375, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 7%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 2 of 5 | 60% |
| Code Quality | 0.08 | 70% | 6 of 8 | 73% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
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
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 17 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: __scopeMenu. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 31 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 1119 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Bundle size | Performance | 32% | The component's built code stays within the organization's budget for its category. | Raw bundle is 36253 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Dependency weight | Performance | 43% | The component delivers little code from outside its own repository. | The component delivers 133.1 KB of code from outside its repository, most of it from @floating-ui/core, @floating-ui/dom, tslib. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 4 deep: 0 interactive, 2 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Collection.Provider
└─ Presence
   └─ Collection.Slot             text from computed
      ├─ MenuRootContentModal     when rootContext.modal is true
      └─ MenuRootContentNonModal  when rootContext.modal is false
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| MenuRootContentModal | — | _not audited_ |
| MenuRootContentNonModal | — | _not audited_ |
| Presence | `@radix-ui/react-presence` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title MenuContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MenuContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Field: [0.82, 0.90]
    OneTimePasswordFieldInput: [0.47, 0.71]
    ToolbarToggleItem: [0.43, 0.83]
    Fieldset: [0.35, 0.90]
    HoverCardContent +1 tied: [0.32, 0.63]
    MenuItem: [0.30, 0.81]
    TooltipContent: [0.28, 0.71]
    CollapsibleContent: [0.08, 0.77]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.05 | 1 | [Field](../tailwindlabs-headlessui/headlessui-react-field.md) |
| 0.08 | 1 | [OneTimePasswordFieldInput](radix-ui-react-one-time-password-field-onetimepasswordfieldinput.md) |
| 0.08 | 1 | [ToolbarToggleItem](radix-ui-react-toolbar-toolbartoggleitem.md) |
| 0.09 | 1 | [Fieldset](../tailwindlabs-headlessui/headlessui-react-fieldset.md) |
| 0.09 | 2 | [HoverCardContent](radix-ui-react-hover-card-hovercardcontent.md), [MenuRadioGroup](radix-ui-react-menu-menuradiogroup.md) |
| 0.09 | 1 | [MenuItem](../tailwindlabs-headlessui/headlessui-react-menuitem.md) |
| 0.10 | 1 | [TooltipContent](radix-ui-react-tooltip-tooltipcontent.md) |
| 0.11 | 1 | [CollapsibleContent](radix-ui-react-collapsible-collapsiblecontent.md) |
| 0.11 | 31 | [AlertDialogAction](radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](radix-ui-react-alert-dialog-alertdialogtrigger.md) and 25 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 31. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `packages/react/menu/src/menu.tsx`
- Read on 2026-12-02
- Fingerprint `cede7fd06da5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
