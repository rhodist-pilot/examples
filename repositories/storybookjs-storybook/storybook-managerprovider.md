---
component: storybookjs/storybook#dist/manager-api/index.js:ManagerProvider
name: ManagerProvider
repository: storybookjs/storybook
origin: installed
owner: null
ownerSource: null
version: 10.5.4
score: 53.99
dimensions:
  accessibility: null
  api-design: 0.5
  code-quality: 0.4333
  composition: 0.625
  dependencies: 1
  documentation: 0
  i18n: 1
  performance: 0.1667
  resilience: 0.6349
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 19
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - few-todos
  - import-hygiene
  - input-documentation
  - loading-state-handling
  - required-input-defaults
  - simple-functions
  - small-files
  - ssr-compatibility
  - state-coverage
  - test-existence
  - tree-shakability
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - vercel/next.js#dist/esm/pages/_document.js:Head
  - vercel/next.js#dist/esm/pages/_document.js:Head
  - storybookjs/storybook#dist/_browser-chunks/WithTooltip-7X4HQR7L.js:Tooltip
  - leboncoin/spark-web#packages/components/src/dialog/DialogCloseButton.tsx:Dialog.CloseButton
  - leboncoin/spark-web#packages/components/src/drawer/DrawerCloseButton.tsx:Drawer.CloseButton
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: b2c6286845e9
---

# ManagerProvider

[← all components](../../README.md) · 54.0 · react · storybookjs/storybook

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ManagerProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Security"]
  curve c["ManagerProvider"]{1.000, 0.500, 0.000, 0.000, 0.167, 0.433, 1.000, 1.000, 0.635, 0.625, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 50%, below threshold |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 0 of 2 | 17%, below threshold |
| Code Quality | 0.08 | 70% | 2 of 6 | 43%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 1 | 100% |
| Resilience & Error Handling | 0.05 | 50% | 2 of 4 | 63% |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 63% |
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
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 98 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 17 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: api, state, provider, store, fullAPI, provider, globalParameters, kindParameters, stories, value, store, provider, singleStory, docsOptions, url, id, url, version, type, source, refId, type, store, fullAPI, provider, globals, storyGlobals, userGlobals, globals, storyGlobals, userGlobals, globals, globalTypes, store, provider, singleStory, store, notifications, notifications, provider, fullAPI, provider, store, navigate, fullAPI, store, fullAPI, provider, fullAPI, store, navigate, provider, state, storyId, viewMode, docsOptions, id, refId, id, refId, storyId, viewMode, id, id, kind, title, story, name, storyId, storyId, args, filters, state, singleStory, store, navigate, provider, fullAPI, userGlobals, initialGlobals, store, asset, subpath, versioned, renderer, ref, color, size, fullAPI, store, provider, data, children, effect, filter, children, universalTestProviderStore, useUniversalStore. |
| Loading state | Resilience & Error Handling | 0% | The component shows that content is on its way while it waits for it. | Handle the loading state explicitly, so users know content is on its way. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 168 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| File size | Code Quality | 0% | The component is small enough to read in one sitting. | The component is 3134 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Typed inputs | API Design | 0% | Every input declares its type. | Add types to every public input. Untyped: api, state, provider, store, fullAPI, provider, globalParameters, kindParameters, stories, value, store, provider, singleStory, docsOptions, url, id, url, version, type, source, refId, type, store, fullAPI, provider, globals, storyGlobals, userGlobals, globals, storyGlobals, userGlobals, globals, globalTypes, store, provider, singleStory, store, notifications, notifications, provider, fullAPI, provider, store, navigate, fullAPI, store, fullAPI, provider, fullAPI, store, navigate, provider, state, storyId, viewMode, docsOptions, id, refId, id, refId, storyId, viewMode, id, id, kind, title, story, name, storyId, storyId, args, filters, state, singleStory, store, navigate, provider, fullAPI, userGlobals, initialGlobals, store, asset, subpath, versioned, renderer, ref, color, size, fullAPI, store, provider, data, children, effect, filter, children, universalTestProviderStore, useUniversalStore. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Missing required inputs | Resilience & Error Handling | 17% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'api', 'provider', 'store', 'fullAPI', 'provider', 'globalParameters', 'kindParameters', 'stories', 'value', 'store', 'provider', 'url', 'id', 'url', 'version', 'source', 'store', 'fullAPI', 'provider', 'globals', 'storyGlobals', 'userGlobals', 'globals', 'storyGlobals', 'userGlobals', 'globals', 'globalTypes', 'store', 'provider', 'store', 'notifications', 'notifications', 'provider', 'fullAPI', 'provider', 'store', 'navigate', 'fullAPI', 'store', 'fullAPI', 'provider', 'fullAPI', 'store', 'navigate', 'provider', 'viewMode', 'id', 'id', 'viewMode', 'id', 'id', 'kind', 'args', 'filters', 'store', 'navigate', 'provider', 'fullAPI', 'userGlobals', 'initialGlobals', 'store', 'versioned', 'renderer', 'fullAPI', 'store', 'provider', 'children', 'effect', 'children', 'universalTestProviderStore', 'useUniversalStore', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Deferred work | Code Quality | 20% | The component's source records little deferred work in comments. | Resolve or file issues for the 4 TODO/FIXME/HACK comment(s). Deferred work belongs in the issue tracker, not the source. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; it is published as a module consumers can import from. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 24 deep import(s) with imports from package entry points, which survive internal restructuring. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Lint violations | Code Quality | 0% | Fix the 147 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Bundle size | Performance | 0% | Raw bundle is 1410098 bytes against a 15360 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |
| Compressed bundle size | Performance | 0% | Gzipped bundle is 210672 bytes against a 5120 byte budget. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. |
| Dependency weight | Performance | 24% | The component delivers 313.8 KB of code from outside its repository, most of it from @storybook/icons, semver, @storybook/global. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. |

## What the linter found

147 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `dist/manager-api/index.js:89` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:112` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:114` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:117` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:121` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:122` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:129` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:131` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:133` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:136` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:156` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:201` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:240` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:269` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:299` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:329` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:332` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:352` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:398` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:408` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:453` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:456` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:469` | `no-unused-expressions` | error | Expected expression to be used |
| `dist/manager-api/index.js:513` | `no-unused-vars` | error | Parameter 'fullAPI' is declared but never used. Unused parameters should start with a '_'. |
| `dist/manager-api/index.js:568` | `no-unused-expressions` | error | Expected expression to be used |

122 more, by rule: `no-unused-expressions` ×104, `react/exhaustive-deps` ×6, `no-unused-vars` ×3, `no-useless-escape` ×2, `unicorn/no-useless-fallback-in-spread` ×2, `constructor-super` ×1, `no-async-promise-executor` ×1, `no-extra-boolean-cast` ×1, `no-self-assign` ×1, `unicorn/no-useless-spread` ×1.

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

4 elements, nested 4 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
EffectOnMount
└─ ManagerContext.Provider
   └─ ManagerConsumer       text from prop
      └─ children           text from prop  ·  slot: default
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| EffectOnMount | — | _not audited_ |
| ManagerConsumer | — | _not audited_ |
| ManagerContext.Provider | — | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ManagerProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ManagerProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    Head · next +1 tied: [0.82, 0.45]
    Tooltip · storybook: [0.71, 0.50]
    Dialog.CloseButton +1 tied: [0.63, 0.90]
    Document · next +1 tied: [0.55, 0.45]
    Dropdown.Popover: [0.30, 0.87]
    NextScript · next +1 tied: [0.17, 0.45]
    DndContext: [0.11, 0.53]
    MeterRoot +1 tied: [0.08, 0.75]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.25 | 2 | [Head · next](../vercel-next-js/next-head.md), [Head · next](../vercel-next-js/next-head.md) |
| 0.26 | 1 | [Tooltip · storybook](storybook-tooltip.md) |
| 0.26 | 2 | [Dialog.CloseButton](../leboncoin-spark-web/spark-ui-components-dialog-closebutton.md), [Drawer.CloseButton](../leboncoin-spark-web/spark-ui-components-drawer-closebutton.md) |
| 0.27 | 2 | [Document · next](../vercel-next-js/next-document.md), [Document · next](../vercel-next-js/next-document.md) |
| 0.29 | 1 | [Dropdown.Popover](../leboncoin-spark-web/spark-ui-components-dropdown-popover.md) |
| 0.30 | 2 | [NextScript · next](../vercel-next-js/next-nextscript.md), [NextScript · next](../vercel-next-js/next-nextscript.md) |
| 0.30 | 1 | [DndContext](../clauderic-dnd-kit/dnd-kit-core-dndcontext.md) |
| 0.30 | 2 | [MeterRoot](../mui-base-ui/base-ui-react-meterroot.md), [ProgressRoot](../mui-base-ui/base-ui-react-progressroot.md) |
| 0.31 | 1 | [EdgeText](../xyflow-xyflow/xyflow-react-edgetext.md) |
| 0.31 | 1 | [CircularMeter.Label](../leboncoin-spark-web/spark-ui-components-circularmeter-label.md) |
| 0.31 | 2 | [Meter.Label](../leboncoin-spark-web/spark-ui-components-meter-label.md), [Progress.Label](../leboncoin-spark-web/spark-ui-components-progress-label.md) |
| 0.32 | 1 | [Dropdown](../react-component-dropdown/rc-component-dropdown-dropdown.md) |
| 0.32 | 2 | [Stepper.DecrementButton](../leboncoin-spark-web/spark-ui-components-stepper-decrementbutton.md), [Stepper.IncrementButton](../leboncoin-spark-web/spark-ui-components-stepper-incrementbutton.md) |
| 0.32 | 1 | [Slider.Thumb](../leboncoin-spark-web/spark-ui-components-slider-thumb.md) |
| 0.33 | 1 | [QRCodeSVG](../react-component-qrcode/rc-component-qrcode-qrcodesvg.md) |
| 0.33 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2019-ui-removescroll.md) |
| 0.33 | 1 | [AlertDialogProvider](../leboncoin-spark-web/spark-ui-components-alertdialogprovider.md) |
| 0.33 | 1 | [MenuPositioner](../mui-base-ui/base-ui-react-menupositioner.md) |
| 0.33 | 1 | [DragOverlay](../clauderic-dnd-kit/dnd-kit-core-dragoverlay.md) |
| 0.33 | 1 | [MenuSubTrigger](../huntabyte-bits-ui/bits-ui-menusubtrigger.md) |
| 0.33 | 1 | [Tooltip · @rc-component/tooltip](../react-component-tooltip/rc-component-tooltip-tooltip.md) |
| 0.34 | 1 | [SelectPositioner](../mui-base-ui/base-ui-react-selectpositioner.md) |
| 0.34 | 1 | [Placeholder](../react-component-tour/rc-component-tour-placeholder.md) |
| 0.34 | 1 | [PreviewCardPositioner](../mui-base-ui/base-ui-react-previewcardpositioner.md) |
| 0.34 | 2 | [ComboboxItemProvider](../leboncoin-spark-web/spark-ui-components-comboboxitemprovider.md), [DropdownItemProvider](../leboncoin-spark-web/spark-ui-components-dropdownitemprovider.md) |
| 0.34 | 1 | [CommandItem](../huntabyte-bits-ui/bits-ui-commanditem.md) |
| 0.34 | 1 | [PopoverPositioner](../mui-base-ui/base-ui-react-popoverpositioner.md) |
| 0.34 | 1 | [SelectItem](../huntabyte-bits-ui/bits-ui-selectitem.md) |
| 0.34 | 1 | [RadioRoot](../mui-base-ui/base-ui-react-radioroot.md) |
| 0.34 | 1 | [ComboboxPositioner](../mui-base-ui/base-ui-react-comboboxpositioner.md) |
| 0.35 | 1 | [MenuRadioItem](../huntabyte-bits-ui/bits-ui-menuradioitem.md) |
| 0.35 | 1 | [NavigationMenuPositioner](../mui-base-ui/base-ui-react-navigationmenupositioner.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `dist/manager-api/index.js`
- Read on 2026-12-02
- Fingerprint `b2c6286845e9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
