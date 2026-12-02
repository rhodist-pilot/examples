---
component: tusen-ai/naive-ui#src/dialog/src/DialogEnvironment.tsx:NDialogEnvironment
name: NDialogEnvironment
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 54.64
dimensions:
  accessibility: null
  api-design: 0.6111
  code-quality: 0.9526
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.27
  resilience: 0
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 18
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - loading-state-handling
  - null-tolerance
  - required-input-defaults
  - semver-compliance
  - small-bundle
  - small-compressed-bundle
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/notification/src/NotificationEnvironment.tsx:NotificationEnvironment
  - tusen-ai/naive-ui#src/modal/src/ModalEnvironment.tsx:NModalEnvironment
  - angular/angular#fesm2022/testing.mjs:RootCmp
  - tusen-ai/naive-ui#src/dropdown/src/DropdownGroup.tsx:DropdownGroup
  - tusen-ai/naive-ui#src/data-table/src/TableParts/SelectionMenu.tsx:SelectionMenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 706f8963d4fc
---

# NDialogEnvironment

[← all components](../../README.md) · 54.6 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title NDialogEnvironment
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["NDialogEnvironment"]{1.000, 0.611, 0.143, 0.000, 0.270, 0.953, 1.000, 0.000, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 61%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 4 · 1 could not be checked | 27%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 95% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 4 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: internalKey, to, onInternalAfterLeave. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 1 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'onInternalAfterLeave', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Bundle size | Performance | 0% | The component's built code stays within the organization's budget for its category. | Raw bundle is 178704 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Compressed bundle size | Performance | 24% | The component's built code, compressed as it is sent, stays within the organization's budget for its category. | Gzipped bundle is 25751 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Typed inputs | API Design | 33% | Every input declares its type. | Add types to every public input. Untyped: to, onInternalAfterLeave. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `src/dialog/src/DialogEnvironment.tsx:163` | `jsx-a11y/no-autofocus` | error | The `autoFocus` attribute is found here, which can cause usability issues for sighted and non-sighted users. |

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
component
└─ NModal
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **component** — Rhodist could not tell what kind of element \<component> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NModal | `../../modal/src/Modal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title NDialogEnvironment
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NDialogEnvironment: [0.93, 0.50] radius: 8, color: #1a7f37
    NotificationEnvironment: [0.82, 0.58]
    NModalEnvironment: [0.48, 0.56]
    RootCmp: [0.35, 0.65]
    DropdownGroup: [0.15, 0.66]
    SelectionMenu: [0.13, 0.73]
    NzListItemExtra: [0.13, 0.90]
    RadioButton: [0.09, 0.89]
    FilterButton: [0.08, 0.62]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.08 | 1 | [NotificationEnvironment](naive-ui-notificationenvironment.md) |
| 0.13 | 1 | [NModalEnvironment](naive-ui-nmodalenvironment.md) |
| 0.15 | 1 | [RootCmp](../angular-angular/angular-router-rootcmp.md) |
| 0.18 | 1 | [DropdownGroup](naive-ui-dropdowngroup.md) |
| 0.18 | 1 | [SelectionMenu](naive-ui-selectionmenu.md) |
| 0.18 | 1 | [NzListItemExtra](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemextra.md) |
| 0.19 | 1 | [RadioButton](../ant-design-ant-design/antd-radiobutton.md) |
| 0.19 | 1 | [FilterButton](naive-ui-filterbutton.md) |
| 0.19 | 6 | [ComboboxPortal](../mui-base-ui/base-ui-react-comboboxportal.md), [MenuPortal](../mui-base-ui/base-ui-react-menuportal.md), [NavigationMenuPortal](../mui-base-ui/base-ui-react-navigationmenuportal.md), [PopoverPortal](../mui-base-ui/base-ui-react-popoverportal.md), [PreviewCardPortal](../mui-base-ui/base-ui-react-previewcardportal.md), [TooltipPortal](../mui-base-ui/base-ui-react-tooltipportal.md) |
| 0.19 | 1 | [ImageIcon](../ant-design-x/ant-design-x-imageicon.md) |
| 0.19 | 1 | [NzGraphDefs](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzgraphdefs.md) |
| 0.19 | 1 | [ToastPositioner](../mui-base-ui/base-ui-react-toastpositioner.md) |
| 0.19 | 1 | [ListyWithForwardRef](../react-component-listy/rc-component-listy-listywithforwardref.md) |
| 0.19 | 1 | [TsConfigProvider](naive-ui-tusimple-theme-tsconfigprovider.md) |
| 0.19 | 1 | [ScrollAreaViewport](../mui-base-ui/base-ui-react-scrollareaviewport.md) |
| 0.19 | 4 | [FormItemCol](naive-ui-formitemcol.md), [FormItemGridItem](naive-ui-formitemgriditem.md), [FormItemRow](naive-ui-formitemrow.md), [Tooltip](naive-ui-tooltip.md) |
| 0.19 | 1 | [BaseAnchor](naive-ui-baseanchor.md) |
| 0.19 | 1 | [NzFormItemFeedbackIcon](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformitemfeedbackicon.md) |
| 0.19 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.19 | 1 | [DialogPortal](../mui-base-ui/base-ui-react-dialogportal.md) |
| 0.20 | 1 | [FormLabel](../radix-ui-primitives/radix-ui-react-form-formlabel.md) |
| 0.20 | 1 | [AnchorAdapter](naive-ui-anchoradapter.md) |
| 0.20 | 2 | [App · next](../vercel-next-js/next-app.md), [App · next](../vercel-next-js/next-app.md) |
| 0.20 | 1 | [FormMessage](../radix-ui-primitives/radix-ui-react-form-formmessage.md) |
| 0.20 | 1 | [Body](naive-ui-body.md) |
| 0.20 | 1 | [CatchAllPage](../tailwindlabs-headlessui/playground-react-catchallpage.md) |
| 0.20 | 1 | [ToastRoot](../mui-base-ui/base-ui-react-toastroot.md) |
| 0.20 | 1 | [NzEmptySimple](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzemptysimple.md) |
| 0.20 | 1 | [NumberFieldScrubArea](../mui-base-ui/base-ui-react-numberfieldscrubarea.md) |
| 0.20 | 2 | [RouterView · vue-router](../vuejs-router/vue-router-routerview.md), [RouterView · vue-router](../vuejs-router/vue-router-routerview.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 6. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/dialog/src/DialogEnvironment.tsx`
- Read on 2026-12-02
- Fingerprint `706f8963d4fc`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
