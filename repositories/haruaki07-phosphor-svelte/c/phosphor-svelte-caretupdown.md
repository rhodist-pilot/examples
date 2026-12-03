---
component: haruaki07/phosphor-svelte#lib/CaretUpDown.svelte:CaretUpDown
name: CaretUpDown
repository: haruaki07/phosphor-svelte
origin: installed
owner: haruaki07
ownerSource: manifest
version: 3.1.1
score: 57.47
dimensions:
  accessibility: 0.625
  api-design: 0.2
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0.2143
  i18n: null
  performance: 0.6667
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - input-defaults
  - input-documentation
  - labels-from-page
  - null-tolerance
  - semantic-elements
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
similar:
  - haruaki07/phosphor-svelte#lib/Acorn.svelte:Acorn
  - haruaki07/phosphor-svelte#lib/AcornIcon.svelte:AcornIcon
  - haruaki07/phosphor-svelte#lib/AddressBook.svelte:AddressBook
  - haruaki07/phosphor-svelte#lib/AddressBookIcon.svelte:AddressBookIcon
  - haruaki07/phosphor-svelte#lib/AddressBookTabs.svelte:AddressBookTabs
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b94bd6c134ed
---

# CaretUpDown

[← all components](../../../README.md) · 57.5 · svelte · haruaki07/phosphor-svelte

**Author:** `haruaki07` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title CaretUpDown
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CaretUpDown"]{0.625, 1.000, 0.200, 0.214, 0.000, 0.667, 1.000, 1.000, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 3 of 5 | 63%, below threshold |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 4 | 20%, below threshold |
| Documentation | 0.10 | 70% | 2 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 67% |
| Code Quality | 0.08 | 70% | 6 of 6 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: children. |
| Labels from the page | Accessibility | 0% | A label or description the page writes on the component reaches the element that carries its role. | Put what the page passes — its attributes on the web, the modifier in Jetpack Compose — on the element that carries the component's role, or accept a label and a description as inputs and set them there. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: children. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

10 elements, nested 2 deep: 0 interactive, 8 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
svg      role="img"
├─ slot  slot: default  ·  when children is true
├─ rect
├─ path  when weight is 'bold'
├─ path  when weight is not 'bold' and weight is 'duotone'
├─ path  when weight is not 'bold' and weight is 'duotone'
├─ path  when weight is not 'bold' and weight is not 'duotone' and weight is 'fill'
├─ path  when weight is not 'bold' and weight is not 'duotone' and weight is not 'fill' and weight is 'light'
├─ path  when weight is not 'bold' and weight is not 'duotone' and weight is not 'fill' and weight is not 'light' and weight is 'regular'
└─ path  when weight is not 'bold' and weight is not 'duotone' and weight is not 'fill' and weight is not 'light' and weight is not 'regular' and weight is 'thin'
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **rect** — Rhodist could not tell what kind of element \<rect> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.

## What it is built on

This component renders no other component.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [ComboboxDemo](../../huntabyte-bits-ui/docs-comboboxdemo.md) | 54.1 |
| [ComboboxDemoAutoScrollDelay](../../huntabyte-bits-ui/docs-comboboxdemoautoscrolldelay.md) | 54.1 |
| [ComboboxDemoTransition](../../huntabyte-bits-ui/docs-comboboxdemotransition.md) | 54.1 |
| [SelectDemo](../../huntabyte-bits-ui/docs-selectdemo.md) | 54.1 |
| [SelectDemoAutoScrollDelay](../../huntabyte-bits-ui/docs-selectdemoautoscrolldelay.md) | 54.1 |
| [SelectDemoCustomValue](../../huntabyte-bits-ui/docs-selectdemocustomvalue.md) | 54.1 |
| [SelectDemoMultiple](../../huntabyte-bits-ui/docs-selectdemomultiple.md) | 54.1 |
| [SelectDemoTransition](../../huntabyte-bits-ui/docs-selectdemotransition.md) | 54.1 |
| [SelectDemoCustom](../../huntabyte-bits-ui/docs-selectdemocustom.md) | 54.6 |
| [CollapsibleDemo](../../huntabyte-bits-ui/docs-collapsibledemo.md) | 57.5 |
| [CollapsibleDemoTransitions](../../huntabyte-bits-ui/docs-collapsibledemotransitions.md) | 57.5 |
| [CollapsibleHiddenUntilFoundDemo](../../huntabyte-bits-ui/docs-collapsiblehiddenuntilfounddemo.md) | 57.5 |
| [HomeSelect](../../huntabyte-bits-ui/docs-homeselect.md) | 60.7 |

## Measures the same as

Rhodist measured this component as identical to at least 6 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [Acorn](../a/phosphor-svelte-acorn.md) | identical |
| [AcornIcon](../a/phosphor-svelte-acornicon.md) | identical |
| [AddressBook](../a/phosphor-svelte-addressbook.md) | identical |
| [AddressBookIcon](../a/phosphor-svelte-addressbookicon.md) | identical |
| [AddressBookTabs](../a/phosphor-svelte-addressbooktabs.md) | identical |
| [AddressBookTabsIcon](../a/phosphor-svelte-addressbooktabsicon.md) | identical |

## How it compares

```mermaid
quadrantChart
    title CaretUpDown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CaretUpDown +40 identical: [0.93, 0.50] radius: 8, color: #1a7f37
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 40 | [Acorn](../a/phosphor-svelte-acorn.md), [AcornIcon](../a/phosphor-svelte-acornicon.md), [AddressBook](../a/phosphor-svelte-addressbook.md), [AddressBookIcon](../a/phosphor-svelte-addressbookicon.md), [AddressBookTabs](../a/phosphor-svelte-addressbooktabs.md), [AddressBookTabsIcon](../a/phosphor-svelte-addressbooktabsicon.md) and 34 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 40. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `lib/CaretUpDown.svelte`
- Read on 2026-12-02
- Fingerprint `b94bd6c134ed`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
