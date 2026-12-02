---
component: angular/components#fesm2022/table.mjs:CdkTable
name: CdkTable
repository: angular/components
origin: installed
owner: null
ownerSource: null
version: 22.3.0
score: 61.11
dimensions:
  accessibility: 0.8889
  api-design: 0.6111
  code-quality: 0.65
  composition: 1
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.6707
  resilience: 0.1667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 19
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - error-containment
  - import-hygiene
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - semantic-elements
  - simple-functions
  - small-bundle
  - small-compressed-bundle
  - small-files
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - NG-ZORRO/ng-zorro-antd#components/list/list-item-cell.ts:NzListItemExtra
  - NG-ZORRO/ng-zorro-antd#components/upload/upload-btn.component.ts:NzUploadBtn
  - NG-ZORRO/ng-zorro-antd#components/avatar/avatar-group.component.ts:NzAvatarGroup
  - NG-ZORRO/ng-zorro-antd#components/breadcrumb/breadcrumb-separator.component.ts:NzBreadCrumbSeparator
  - NG-ZORRO/ng-zorro-antd#components/check-list/check-list-button.component.ts:NzCheckListButton
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 6f0c5bc1d70f
---

# CdkTable

[← all components](../../README.md) · 61.1 · angular · angular/components

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title CdkTable
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["CdkTable"]{0.889, 1.000, 0.611, 0.000, 0.000, 0.671, 0.650, 1.000, 0.167, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 | 89% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 61%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 4 of 6 | 67% |
| Code Quality | 0.08 | 70% | 3 of 6 · 2 could not be checked | 65%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 17%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

2 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: trackBy, dataSource, onContentChanged. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 151177 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 2597 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Typed inputs | API Design | 33% | Every input declares its type. | Add types to every public input. Untyped: trackBy, dataSource. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Compressed bundle size | Performance | 52% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 20168 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Semantic elements | Accessibility | 67% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read the code its authors wrote.** The only code available is what a build produced, not the code its authors wrote, which is usual for an installed package. The checks on how code is written are left out, because nobody chose the code a build generates and nobody can fix it there. Left out: Lint violations (Code Quality), Framework practices (Code Quality).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 2 deep: 0 interactive, 4 shown only under a condition, and 3 places where it accepts other content. Read from the source code; the component was never run.

```text
cdk-table
├─ ng-content  slot: caption
├─ ng-content  slot: colgroup, col
├─ ng-content  slot: default  ·  when _isServer is true
├─ thead       when _isNativeHtmlTable is true  ·  role="rowgroup"
├─ tbody       when _isNativeHtmlTable is true  ·  role="rowgroup"
└─ tfoot       when _isNativeHtmlTable is true  ·  role="rowgroup"
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **cdk-table** — Rhodist could not tell what kind of element \<cdk-table> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title CdkTable
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    CdkTable: [0.93, 0.50] radius: 8, color: #1a7f37
    NzListItemExtra: [0.82, 0.71]
    NzUploadBtn: [0.31, 0.55]
    NzAvatarGroup +10 tied: [0.30, 0.78]
    NzFormItem: [0.27, 0.68]
    NzOverflowContainer: [0.20, 0.58]
    NzMenuGroup: [0.16, 0.67]
    NzRadioGroup: [0.09, 0.72]
    WaTabPanel: [0.08, 0.90]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.32 | 1 | [NzUploadBtn](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzuploadbtn.md) |
| 0.32 | 11 | [NzAvatarGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzavatargroup.md), [NzBreadCrumbSeparator](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbreadcrumbseparator.md), [NzCheckListButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklistbutton.md), [NzContent](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcontent.md), [NzFooter](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfooter.md), [NzFormSplit](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformsplit.md) and 5 more |
| 0.32 | 1 | [NzFormItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitem.md) |
| 0.32 | 1 | [NzOverflowContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzoverflowcontainer.md) |
| 0.32 | 1 | [NzMenuGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmenugroup.md) |
| 0.33 | 1 | [NzRadioGroup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzradiogroup.md) |
| 0.33 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.33 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.33 | 1 | [NzListItemAction](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemaction.md) |
| 0.33 | 1 | [NzResizeHandle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzresizehandle.md) |
| 0.33 | 1 | [TableCaption](../huntabyte-bits-ui/docs-tablecaption.md) |
| 0.33 | 4 | [CellSignalNone](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnone.md), [CellSignalNoneIcon](../haruaki07-phosphor-svelte/c/phosphor-svelte-cellsignalnoneicon.md), [WifiNone](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinone.md), [WifiNoneIcon](../haruaki07-phosphor-svelte/w/phosphor-svelte-wifinoneicon.md) |
| 0.34 | 1 | [NzTextareaCount](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztextareacount.md) |
| 0.34 | 13 | [Acorn](../haruaki07-phosphor-svelte/a/phosphor-svelte-acorn.md), [AcornIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-acornicon.md), [AddressBook](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbook.md), [AddressBookIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbookicon.md), [AddressBookTabs](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbooktabs.md), [AddressBookTabsIcon](../haruaki07-phosphor-svelte/a/phosphor-svelte-addressbooktabsicon.md) and 7 more |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 13. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `fesm2022/table.mjs`
- Read on 2026-12-02
- Fingerprint `6f0c5bc1d70f`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
