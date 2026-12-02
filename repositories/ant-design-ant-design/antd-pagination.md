---
component: ant-design/ant-design#components/pagination/Pagination.tsx:Pagination
name: Pagination
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 62.86
dimensions:
  accessibility: null
  api-design: 0.56
  code-quality: 0.8211
  composition: 0.75
  dependencies: 1
  documentation: 0.1667
  i18n: 0
  performance: 0.5
  resilience: 0.125
  security: 1
  testing: 0.54
  token-compliance: 1
  versioning: 0.6667
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - deprecation-hygiene
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - simple-functions
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/border-beam/BorderBeam.tsx:BorderBeam
  - ant-design/ant-design#components/transfer/Actions.tsx:Transfer.Operation
  - ant-design/ant-design#components/carousel/index.tsx:Carousel
  - ant-design/ant-design#components/notification/PureList.tsx:PureList
  - tusen-ai/naive-ui#src/dropdown/src/DropdownMenu.tsx:DropdownMenu
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a7cd2d7c66e5
---

# Pagination

[← all components](../../README.md) · 62.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Pagination
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Pagination"]{1.000, 0.560, 0.167, 0.540, 0.500, 0.821, 1.000, 0.000, 0.125, 0.750, 0.667, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 4 | 56%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 17%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 82% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 13%, below threshold |
| Composition & Integration | 0.03 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 3 | 67% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Deprecations | Versioning & Stability | 0% | Every deprecated input is marked as deprecated and says what to use instead. | Annotate deprecated inputs and include migration guidance naming what to use instead: selectComponentClass. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input documentation | Documentation | 8% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: showQuickJumper, size, responsive, role, totalBoundaryShowSizeChanger, rootClassName, components, showSizeChanger, selectComponentClass, classNames, styles. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 25% | Every optional input can be left out without breaking the component. | Add defensive access for the 9 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 6 deep import(s) with imports from package entry points, which survive internal restructuring. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/pagination/Pagination.tsx:250` | `jsx-a11y/anchor-is-valid` | error | Missing `href` attribute for the `a` element. |
| `components/pagination/Pagination.tsx:263` | `jsx-a11y/anchor-is-valid` | error | Missing `href` attribute for the `a` element. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
├─ BorderedStyle  when token.wireframe is true
└─ RcPagination
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BorderedStyle | `./style/bordered` | _not audited_ |
| RcPagination | `@rc-component/pagination` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Pagination
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Pagination: [0.93, 0.50] radius: 8, color: #1a7f37
    BorderBeam: [0.82, 0.65]
    Transfer.Operation: [0.71, 0.72]
    Carousel: [0.34, 0.88]
    PureList · antd: [0.15, 0.70]
    DropdownMenu: [0.13, 0.54]
    Loader: [0.09, 0.40]
    Card.Grid: [0.08, 0.90]
    PureList · antd: [0.08, 0.58]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.28 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.31 | 1 | [Carousel](antd-carousel.md) |
| 0.32 | 1 | [PureList · antd](antd-components-notification-purelist-purelist.md) |
| 0.32 | 1 | [DropdownMenu](../tusen-ai-naive-ui/naive-ui-dropdownmenu.md) |
| 0.33 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.33 | 1 | [Card.Grid](antd-card-grid.md) |
| 0.33 | 1 | [PureList · antd](antd-components-message-purelist-purelist.md) |
| 0.33 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.33 | 1 | [Skeleton.Input](antd-skeleton-input.md) |
| 0.33 | 1 | [Skeleton.Button](antd-skeleton-button.md) |
| 0.33 | 1 | [Looper](antd-looper.md) |
| 0.34 | 1 | [Table.Grid](../leboncoin-spark-web/spark-ui-components-table-grid.md) |
| 0.34 | 1 | [PurePanel · antd](antd-components-float-button-purepanel-purepanel.md) |
| 0.34 | 1 | [TourPanel](antd-tourpanel.md) |
| 0.34 | 1 | [Space.Compact](antd-space-compact.md) |
| 0.34 | 1 | [Circle](antd-circle.md) |
| 0.34 | 1 | [Line](antd-line.md) |
| 0.34 | 1 | [NzBadgeSup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) |
| 0.34 | 1 | [Steps](antd-components-progress-steps-steps.md) |
| 0.34 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.34 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.34 | 1 | [Watermark](antd-watermark.md) |
| 0.35 | 1 | [Image.PreviewGroup](antd-image-previewgroup.md) |
| 0.35 | 1 | [Result](../tusen-ai-naive-ui/naive-ui-result.md) |
| 0.35 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-transfer-src-transferlistitem-transferlistitem.md) |
| 0.35 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.35 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.35 | 1 | [Meta](antd-meta.md) |
| 0.35 | 1 | [TransferListItem · naive-ui](../tusen-ai-naive-ui/naive-ui-src-legacy-transfer-src-transferlistitem-transferlistitem.md) |
| 0.35 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.35 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.35 | 1 | [Col](antd-col.md) |
| 0.35 | 1 | [Form.List](antd-form-list.md) |
| 0.36 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.36 | 1 | [Skeleton](antd-skeleton.md) |
| 0.36 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.36 | 2 | [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabgroupdefaults-8039e8f2-indicator.md), [Indicator · spark](../leboncoin-spark-android/spark-com-adevinta-spark-components-tab-tabrowdefaults-01ba78c1-indicator.md) |
| 0.36 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/pagination/Pagination.tsx`
- Read on 2026-12-02
- Fingerprint `a7cd2d7c66e5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
