---
component: ant-design/ant-design#components/breadcrumb/Breadcrumb.tsx:Breadcrumb
name: Breadcrumb
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.69
dimensions:
  accessibility: null
  api-design: 0.6889
  code-quality: 0.8368
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.1923
  security: 0.8696
  testing: 0.54
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - import-hygiene
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - simple-functions
  - usage-examples
  - usage-guidance
  - validated-urls
similar:
  - ant-design/ant-design#components/list/Item.tsx:List.Item
  - ant-design/ant-design#components/timeline/Timeline.tsx:Timeline
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
  - ant-design/ant-design#components/tabs/index.tsx:Tabs
  - leboncoin/spark-web#packages/components/src/table/TableBody.tsx:Table.Body
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8c95834cc7b2
---

# Breadcrumb

[← all components](../../README.md) · 69.7 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Breadcrumb
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Breadcrumb"]{1.000, 0.689, 0.143, 0.540, 0.500, 0.837, 1.000, 0.800, 0.192, 1.000, 1.000, 0.870}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 69%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 2 of 4 | 54%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 84% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 19%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 6 of 7 | 87%, below threshold |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, params, separator, dropdownIcon, style, className, rootClassName, children, routes, items, classNames, styles, itemRender. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Unsafe URLs | Security | 0% | Every dynamic value placed in a URL is validated first. | Validate or sanitize dynamic values interpolated into URL-position attributes (href, src, action). Unsanitized URLs enable open redirects and injection. |
| Input defaults | API Design | 10% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, disabled, overflow, boundary. |
| Complexity | Code Quality | 30% | No function in the component is too complex to follow. | The most complex function scores 24 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: separator (slot), dropdownIcon (slot). |
| Missing optional inputs | Resilience & Error Handling | 38% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
BreadcrumbContext.Provider
└─ nav
   └─ ol                    text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| BreadcrumbContext.Provider | `./BreadcrumbContext` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Breadcrumb
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Breadcrumb: [0.93, 0.50] radius: 8, color: #1a7f37
    List.Item: [0.82, 0.63]
    Timeline: [0.52, 0.10]
    InputNumber: [0.41, 0.77]
    Tabs: [0.23, 0.63]
    Table.Body: [0.19, 0.79]
    Meta: [0.14, 0.53]
    Form.ErrorList: [0.11, 0.65]
    Breadcrumb.Item: [0.08, 0.74]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.29 | 1 | [List.Item](antd-list-item.md) |
| 0.33 | 1 | [Timeline](antd-timeline.md) |
| 0.34 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.36 | 1 | [Tabs](antd-tabs.md) |
| 0.37 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.38 | 1 | [Meta](antd-meta.md) |
| 0.38 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.38 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.38 | 1 | [Tag](antd-tag.md) |
| 0.39 | 1 | [List](antd-list.md) |
| 0.39 | 1 | [Result](antd-result.md) |
| 0.39 | 1 | [Button.Group](antd-button-group.md) |
| 0.39 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.40 | 1 | [Table.BulkBar](../leboncoin-spark-web/spark-ui-components-table-bulkbar.md) |
| 0.40 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.40 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.40 | 1 | [Listy](antd-listy.md) |
| 0.40 | 1 | [Empty](antd-components-empty-index-empty.md) |
| 0.40 | 1 | [Space](antd-space.md) |
| 0.40 | 1 | [Descriptions](antd-descriptions.md) |
| 0.40 | 1 | [Indicator](antd-indicator.md) |
| 0.40 | 1 | [App](antd-app.md) |
| 0.41 | 1 | [PurePanel · antd](antd-components-notification-purepanel-purepanel.md) |
| 0.41 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.41 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.41 | 1 | [Form.List](antd-form-list.md) |
| 0.41 | 1 | [Collapse](antd-collapse.md) |
| 0.41 | 1 | [Announce](../radix-ui-primitives/radix-ui-react-announce-announce.md) |
| 0.41 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.41 | 1 | [Badge](antd-badge.md) |
| 0.41 | 1 | [Carousel](../leboncoin-spark-web/spark-ui-components-carousel.md) |
| 0.41 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.41 | 1 | [Input](antd-input.md) |
| 0.41 | 1 | [Form](antd-form.md) |
| 0.41 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.41 | 1 | [PurePanel · antd](antd-components-message-purepanel-purepanel.md) |
| 0.42 | 1 | [PureList](antd-components-notification-purelist-purelist.md) |
| 0.42 | 1 | [Badge.Ribbon](antd-badge-ribbon.md) |
| 0.42 | 1 | [TableRootWrapper](../leboncoin-spark-web/spark-ui-components-tablerootwrapper.md) |
| 0.42 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |

## Where these numbers came from

- Source: `components/breadcrumb/Breadcrumb.tsx`
- Read on 2026-12-02
- Fingerprint `8c95834cc7b2`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
