---
component: ant-design/ant-design#components/tree/DirectoryTree.tsx:Tree.DirectoryTree
name: Tree.DirectoryTree
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 71.17
dimensions:
  accessibility: null
  api-design: 0.8
  code-quality: 0.9316
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.62
  token-compliance: 1
  versioning: 1
findings: 11
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - usage-examples
  - usage-guidance
similar:
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialogAction
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialogCancel
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialogDescription
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialogOverlay
  - radix-ui/primitives#packages/react/alert-dialog/src/alert-dialog.tsx:AlertDialogTitle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: fb483f2a9f63
---

# Tree.DirectoryTree

[← all components](../../README.md) · 71.2 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tree.DirectoryTree
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Tree.DirectoryTree"]{1.000, 0.800, 0.143, 0.620, 0.500, 0.932, 1.000, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 4 | 62% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 93% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 0%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: expandAction. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 3 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Tree
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Tree](antd-tree.md) | `./Tree` | 74.6 |

## Measures the same as

Rhodist measured this component as identical to at least 6 other components, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md) | identical |
| [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md) | identical |
| [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md) | identical |
| [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md) | identical |
| [AlertDialogTitle](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md) | identical |
| [AlertDialogTrigger](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) | identical |

## How it compares

```mermaid
quadrantChart
    title Tree.DirectoryTree
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tree.DirectoryTree +40 identical: [0.93, 0.50] radius: 8, color: #1a7f37
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 40 | [AlertDialogAction](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogaction.md), [AlertDialogCancel](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogcancel.md), [AlertDialogDescription](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogdescription.md), [AlertDialogOverlay](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogoverlay.md), [AlertDialogTitle](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtitle.md), [AlertDialogTrigger](../radix-ui-primitives/radix-ui-react-alert-dialog-alertdialogtrigger.md) and 34 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 40. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tree/DirectoryTree.tsx`
- Read on 2026-12-02
- Fingerprint `fb483f2a9f63`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
