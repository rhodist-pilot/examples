---
component: ant-design/ant-design#components/anchor/Anchor.tsx:Anchor
name: Anchor
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 65.87
dimensions:
  accessibility: null
  api-design: 0.6125
  code-quality: 0.7605
  composition: 0.625
  dependencies: 1
  documentation: 0.188
  i18n: 0.4
  performance: 0.5
  resilience: 0.1842
  security: 1
  testing: 0.6462
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - pluralization
  - simple-functions
  - ssr-compatibility
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
  - ant-design/ant-design#components/dropdown/dropdown.tsx:Dropdown
  - ant-design/ant-design#components/float-button/BackTop.tsx:BackTop
  - ant-design/ant-design#components/cascader/index.tsx:Cascader
  - ant-design/ant-design#components/form/ErrorList.tsx:Form.ErrorList
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 1af9243eecc1
---

# Anchor

[← all components](../../README.md) · 65.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Anchor
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Anchor"]{1.000, 0.613, 0.188, 0.646, 0.500, 0.760, 1.000, 0.400, 0.184, 0.625, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 61%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 19%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 65% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 76% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 40%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 18%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 63% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 44 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| SSR compatibility | Composition & Integration | 0% | The component can render on a server, where browser-only APIs do not exist. | Guard browser-specific API access with environment checks. Touching browser-only APIs during server rendering crashes the render. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input documentation | Documentation | 16% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, classNames, styles, children, offsetTop, bounds, affix, showInkInFixed, getContainer, onClick, items, direction, replace. |
| Input defaults | API Design | 19% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 37% | Every optional input can be left out without breaking the component. | Add defensive access for the 12 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/anchor/Anchor.tsx:402` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'setCurrentActiveLink' |
| `components/anchor/Anchor.tsx:407` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'updateInk' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 0 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
AnchorContext.Provider  text from computed
└─ Affix                text from prop  ·  when affix is true
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Affix](antd-affix.md) | `../affix` | 73.5 |
| AnchorContext.Provider | `./context` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Anchor
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Anchor: [0.93, 0.50] radius: 8, color: #1a7f37
    Collapse: [0.82, 0.90]
    Dropdown: [0.68, 0.69]
    BackTop: [0.38, 0.77]
    Cascader: [0.21, 0.69]
    Form.ErrorList: [0.20, 0.76]
    Timeline: [0.13, 0.35]
    OverrideProvider: [0.12, 0.74]
    Alert: [0.08, 0.70]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Collapse](antd-collapse.md) |
| 0.30 | 1 | [Dropdown](antd-dropdown.md) |
| 0.34 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.37 | 1 | [Cascader](antd-cascader.md) |
| 0.37 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.38 | 1 | [Timeline](antd-timeline.md) |
| 0.38 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.38 | 1 | [Alert](antd-alert.md) |
| 0.39 | 1 | [Watermark](antd-watermark.md) |
| 0.39 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.39 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.39 | 1 | [Affix](antd-affix.md) |
| 0.40 | 1 | [List.Item](antd-list-item.md) |
| 0.40 | 1 | [Masonry](antd-masonry.md) |
| 0.40 | 1 | [Dropdown.Button](antd-dropdown-button.md) |
| 0.41 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.41 | 1 | [Transfer](antd-transfer.md) |
| 0.41 | 1 | [Tag](antd-tag.md) |
| 0.42 | 1 | [NzCheckList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) |
| 0.42 | 1 | [Form.List](antd-form-list.md) |
| 0.42 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.42 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.42 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.42 | 1 | [Breadcrumb](antd-breadcrumb.md) |
| 0.42 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.42 | 1 | [Pagination](antd-pagination.md) |
| 0.43 | 1 | [Indicator](antd-indicator.md) |
| 0.43 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.43 | 1 | [ListItem · antd](antd-components-transfer-listitem-listitem.md) |
| 0.43 | 1 | [PureList · antd](antd-components-notification-purelist-purelist.md) |
| 0.44 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.44 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.44 | 1 | [Badge](antd-badge.md) |
| 0.44 | 1 | [PaginationProvider](../leboncoin-spark-web/spark-ui-components-paginationprovider.md) |
| 0.44 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.44 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.44 | 1 | [ListItem · antd](antd-components-upload-uploadlist-listitem-listitem.md) |
| 0.44 | 1 | [Card](antd-card.md) |
| 0.44 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.44 | 1 | [PureList · antd](antd-components-message-purelist-purelist.md) |

## Where these numbers came from

- Source: `components/anchor/Anchor.tsx`
- Read on 2026-12-02
- Fingerprint `1af9243eecc1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
