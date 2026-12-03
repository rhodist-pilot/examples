---
component: storybookjs/storybook#dist/components/index.js:Link2
name: Link2
repository: storybookjs/storybook
origin: installed
owner: null
ownerSource: null
version: 10.5.4
score: 55.56
dimensions:
  accessibility: null
  api-design: 0.6
  code-quality: 0.45
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.5
  resilience: 0.6667
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 16
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - few-todos
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - react-component/util#es/Portal.js:Portal
  - mui/base-ui#toast/description/ToastDescription.mjs:ToastDescription
  - mui/base-ui#toast/title/ToastTitle.mjs:ToastTitle
  - floating-ui/floating-ui#dist/floating-ui.react.mjs:CompositeItem
  - mui/base-ui#slider/value/SliderValue.mjs:SliderValue
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 390ee8855cb3
---

# Link2

[← all components](../../README.md) · 55.6 · react · storybookjs/storybook

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Link2
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["Link2"]{1.000, 0.600, 0.000, 0.000, 0.500, 0.450, 1.000, 1.000, 0.667, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 13 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 60%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 2 of 6 | 45%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 3 | 67% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 17 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: cancel, children, onClick, withArrow, containsIcon, className, isButton, href. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 328 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 15635 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: cancel, children, onClick, withArrow, containsIcon, className, isButton, href. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Deferred work | Code Quality | 40% | The component's source records little deferred work in comments. | Resolve or file issues for the 3 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 90 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 739 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 2370780 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 350680 bytes against a 10240 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 28% | The component delivers 253.4 KB of code from outside its repository, most of it from @storybook/icons, use-sync-external-store, @storybook/global. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

739 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/components/index.js:98` | `unicorn/prefer-string-starts-ends-with` | error | Prefer String#startsWith over a regex with a caret. |
| `dist/components/index.js:674` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1137` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1155` | `no-unused-vars` | error | Identifier 'React7' is imported but never used. |
| `dist/components/index.js:1159` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1171` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1189` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1216` | `no-unused-vars` | error | Variable 'Slottable' is declared but never used. Unused variables should start with a '_'. |
| `dist/components/index.js:1224` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1280` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1283` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1286` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1300` | `no-unused-vars` | error | Identifier '$670gB$useLayoutEffect' is imported but never used. |
| `dist/components/index.js:1300` | `no-unused-vars` | error | Identifier '$670gB$useMemo' is imported but never used. |
| `dist/components/index.js:1313` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1324` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1339` | `no-unused-vars` | error | Parameter 'onStoreChange' is declared but never used. Unused parameters should start with a '_'. |
| `dist/components/index.js:1349` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1356` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1363` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1370` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1385` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1401` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1430` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/components/index.js:1457` | `no-unused-expressions` | error | Expected expression to be used |

714 more, by rule: `no-unused-expressions` ×609, `no-unused-vars` ×75, `react/no-this-in-sfc` ×22, `constructor-super` ×5, `no-constant-binary-expression` ×1, `react/exhaustive-deps` ×1, `unicorn/no-useless-spread` ×1.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Read what the component renders.** Rhodist could not work out from the source code what the component renders, usually because it is built in a way Rhodist cannot follow yet. The checks that look at what it renders are left out rather than passed. Left out: Semantic elements (Accessibility), Valid roles (Accessibility), Required annotations (Accessibility), Defined annotations (Accessibility), Annotation values (Accessibility), Exposed controls (Accessibility), Labels from the page (Accessibility), Keyboard operability (Accessibility), Focus management (Accessibility), Button names (Accessibility), Link names (Accessibility), Form field names (Accessibility), Image names (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

> [!WARNING]
>
> Rhodist could not work out what this component renders. Accessibility is left out of its score rather than scored, because every accessibility check looks at what the component renders.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Link2
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Link2: [0.93, 0.50] radius: 8, color: #1a7f37
    Portal: [0.82, 0.81]
    ToastDescription +1 tied: [0.81, 0.80]
    CompositeItem: [0.67, 0.54]
    SliderValue: [0.65, 0.90]
    ComboboxEmpty +8 tied: [0.50, 0.83]
    ContextMenuTrigger: [0.19, 0.70]
    NumberFieldScrubAreaCursor: [0.10, 0.75]
    Tooltip: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Portal](../react-component-util/rc-component-util-portal.md) |
| 0.28 | 2 | [ToastDescription](../mui-base-ui/base-ui-react-toastdescription.md), [ToastTitle](../mui-base-ui/base-ui-react-toasttitle.md) |
| 0.28 | 1 | [CompositeItem](../floating-ui-floating-ui/floating-ui-react-compositeitem.md) |
| 0.28 | 1 | [SliderValue](../mui-base-ui/base-ui-react-slidervalue.md) |
| 0.29 | 9 | [ComboboxEmpty](../mui-base-ui/base-ui-react-comboboxempty.md), [ComboboxStatus](../mui-base-ui/base-ui-react-comboboxstatus.md), [DialogViewport](../mui-base-ui/base-ui-react-dialogviewport.md), [MenuViewport](../mui-base-ui/base-ui-react-menuviewport.md), [MeterValue](../mui-base-ui/base-ui-react-metervalue.md), [PopoverViewport](../mui-base-ui/base-ui-react-popoverviewport.md) and 3 more |
| 0.29 | 1 | [ContextMenuTrigger](../mui-base-ui/base-ui-react-contextmenutrigger.md) |
| 0.29 | 1 | [NumberFieldScrubAreaCursor](../mui-base-ui/base-ui-react-numberfieldscrubareacursor.md) |
| 0.29 | 1 | [Tooltip](storybook-tooltip.md) |
| 0.30 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.30 | 1 | [FilterDropdownInput](../mui-base-ui/base-ui-react-filterdropdowninput.md) |
| 0.30 | 2 | [AccordionPanel](../mui-base-ui/base-ui-react-accordionpanel.md), [CollapsiblePanel](../mui-base-ui/base-ui-react-collapsiblepanel.md) |
| 0.31 | 1 | [AccordionTrigger](../mui-base-ui/base-ui-react-accordiontrigger.md) |
| 0.31 | 1 | [SelectValue](../mui-base-ui/base-ui-react-selectvalue.md) |
| 0.31 | 4 | [FieldError](../mui-base-ui/base-ui-react-fielderror.md), [ItemIndicator](../mui-base-ui/base-ui-react-itemindicator.md), [OTPFieldInput](../mui-base-ui/base-ui-react-otpfieldinput.md), [SelectScrollArrow](../mui-base-ui/base-ui-react-selectscrollarrow.md) |
| 0.31 | 2 | [ComboboxTrigger](../mui-base-ui/base-ui-react-comboboxtrigger.md), [SelectTrigger](../mui-base-ui/base-ui-react-selecttrigger.md) |
| 0.31 | 4 | [DrawerSwipeArea](../mui-base-ui/base-ui-react-drawerswipearea.md), [FieldLabel](../mui-base-ui/base-ui-react-fieldlabel.md), [ToastAction](../mui-base-ui/base-ui-react-toastaction.md), [ToastClose](../mui-base-ui/base-ui-react-toastclose.md) |
| 0.31 | 1 | [AvatarImage](../mui-base-ui/base-ui-react-avatarimage.md) |
| 0.31 | 1 | [NavigationMenuContent](../huntabyte-bits-ui/bits-ui-navigationmenucontent.md) |
| 0.31 | 1 | [NavigationMenuIndicator](../huntabyte-bits-ui/bits-ui-navigationmenuindicator.md) |
| 0.31 | 3 | [ComboboxGroupLabel](../mui-base-ui/base-ui-react-comboboxgrouplabel.md), [DialogDescription](../mui-base-ui/base-ui-react-dialogdescription.md), [DialogTitle](../mui-base-ui/base-ui-react-dialogtitle.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 9. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/components/index.js`
- Read on 2026-12-02
- Fingerprint `390ee8855cb3`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
