---
component: tusen-ai/naive-ui#src/_internal/loading/src/Loading.tsx:Loading
name: Loading
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 71.52
dimensions:
  accessibility: 0.8421
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8182
  resilience: 1
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 11
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - input-documentation
  - semantic-elements
  - semver-compliance
  - state-coverage
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#scripts/site/doc/app/fixed-widgets/theming-icon.ts:ThemingIcon
  - vendor/chart-kit#dist/index.js:Sparkline
  - haruaki07/phosphor-svelte#lib/CellSignalNone.svelte:CellSignalNone
  - haruaki07/phosphor-svelte#lib/CellSignalNoneIcon.svelte:CellSignalNoneIcon
  - haruaki07/phosphor-svelte#lib/WifiNone.svelte:WifiNone
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: b59d196f071d
---

# Loading

[← all components](../../README.md) · 71.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Loading
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Loading"]{0.842, 1.000, 1.000, 0.000, 0.000, 0.818, 1.000, 1.000, 1.000, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 5 of 6 · 1 could not be checked | 84% |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 4 | 100% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: clsPrefix, show. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                       name "loading"  ·  role="img"  ·  aria-label="loading"
└─ NIconSwitchTransition
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NIconSwitchTransition | `../../icon-switch-transition` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Loading
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Loading: [0.93, 0.50] radius: 8, color: #1a7f37
    ThemingIcon: [0.82, 0.43]
    Sparkline: [0.52, 0.33]
    CellSignalNone +3 tied: [0.41, 0.10]
    CollapseItemContent: [0.14, 0.39]
    Acorn +32 tied: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.16 | 1 | [ThemingIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-themingicon.md) |
| 0.16 | 1 | [Sparkline](../vendor-chart-kit/vendor-chart-kit-sparkline.md) |
| 0.17 | 4 | [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md), [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md), [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md), [WifiNoneIcon](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinoneicon.md) |
| 0.18 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.18 | 33 | [Acorn](../haruaki07-phosphor-svelte/a/phosphor-svelte-acorn.md), [AcornIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-acornicon.md), [AddressBook](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbook.md), [AddressBookIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbookicon.md), [AddressBookTabs](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbooktabs.md), [AddressBookTabsIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbooktabsicon.md) and 27 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 33. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/_internal/loading/src/Loading.tsx`
- Read on 2026-12-02
- Fingerprint `b59d196f071d`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
