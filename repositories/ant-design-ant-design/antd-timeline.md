---
component: ant-design/ant-design#components/timeline/Timeline.tsx:Timeline
name: Timeline
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 61.95
dimensions:
  accessibility: null
  api-design: 0.4861
  code-quality: 0.9763
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0
  performance: 0.5
  resilience: 0.1
  security: 1
  testing: 0.4
  token-compliance: 1
  versioning: 0.6667
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - deprecation-hygiene
  - edge-case-coverage
  - element-access
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - input-naming
  - null-tolerance
  - pluralization
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/list/Item.tsx:List.Item
  - ant-design/ant-design#components/space/index.tsx:Space
  - ant-design/ant-design#components/input-number/index.tsx:InputNumber
  - ant-design/ant-design#components/breadcrumb/Breadcrumb.tsx:Breadcrumb
  - ant-design/ant-design#components/collapse/CollapsePanel.tsx:CollapsePanel
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ed73477336c1
---

# Timeline

[← all components](../../README.md) · 62.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Timeline
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Timeline"]{1.000, 0.486, 0.143, 0.400, 0.500, 0.976, 1.000, 0.000, 0.100, 1.000, 0.667, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 49%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 1 of 4 | 40%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 98% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 10%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 2 of 3 | 67% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Deprecations | Versioning & Stability | 0% | Every deprecated input is marked as deprecated and says what to use instead. | Annotate deprecated inputs and include migration guidance naming what to use instead: pending, pendingDot. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, style, classNames, styles, rootClassName, variant, mode, orientation, titleSpan, items, children, pending, pendingDot, reverse. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 8% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 20% | Every optional input can be left out without breaking the component. | Add defensive access for the 12 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Input naming | API Design | 33% | Every input's name follows the organization's convention for its kind of input. | Rename inputs to follow the org's conventions: pending (slot), pendingDot (slot). |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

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
InternalContext.Provider
└─ UnstableContext.Provider
   └─ Steps
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| InternalContext.Provider | `../steps/context` | _not audited_ |
| Steps | `../steps` | _not audited_ |
| UnstableContext.Provider | `@rc-component/steps` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Timeline
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Timeline: [0.93, 0.50] radius: 8, color: #1a7f37
    List.Item: [0.82, 0.80]
    Space: [0.41, 0.80]
    InputNumber: [0.37, 0.88]
    Breadcrumb: [0.31, 0.73]
    CollapsePanel: [0.28, 0.90]
    Tag: [0.16, 0.85]
    Card: [0.10, 0.86]
    Descriptions: [0.08, 0.85]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [List.Item](antd-list-item.md) |
| 0.32 | 1 | [Space](antd-space.md) |
| 0.32 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.33 | 1 | [Breadcrumb](antd-breadcrumb.md) |
| 0.33 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.34 | 1 | [Tag](antd-tag.md) |
| 0.35 | 1 | [Card](antd-card.md) |
| 0.35 | 1 | [Descriptions](antd-descriptions.md) |
| 0.35 | 1 | [PurePanel](antd-components-notification-purepanel-purepanel.md) |
| 0.35 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.36 | 1 | [List](antd-list.md) |
| 0.36 | 1 | [Tabs](antd-tabs.md) |
| 0.36 | 1 | [DrawerPanel](antd-drawerpanel.md) |
| 0.36 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.36 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.36 | 1 | [Form.List](antd-form-list.md) |
| 0.36 | 1 | [ComponentPreview](../huntabyte-bits-ui/docs-componentpreview.md) |
| 0.36 | 1 | [Meta](antd-meta.md) |
| 0.36 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.37 | 1 | [Tree](antd-tree.md) |
| 0.37 | 1 | [DemoCodeContainer](../huntabyte-bits-ui/docs-democodecontainer.md) |
| 0.37 | 1 | [Collapse](antd-collapse.md) |
| 0.37 | 1 | [Button.Group](antd-button-group.md) |
| 0.37 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.38 | 1 | [Badge](antd-badge.md) |
| 0.38 | 1 | [Indicator](antd-indicator.md) |
| 0.38 | 1 | [FormItemInput](antd-formiteminput.md) |
| 0.38 | 1 | [Anchor](antd-anchor.md) |
| 0.38 | 1 | [Spin](antd-spin.md) |
| 0.38 | 1 | [Avatar.Group](antd-avatar-group.md) |
| 0.38 | 1 | [Cell](antd-cell.md) |
| 0.38 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |
| 0.38 | 1 | [SwitcherIconCom](antd-switchericoncom.md) |
| 0.38 | 1 | [Card.Meta](antd-card-meta.md) |
| 0.39 | 1 | [LinkBox.Raised](../leboncoin-spark-web/spark-ui-components-linkbox-raised.md) |
| 0.39 | 1 | [Dropdown](antd-dropdown.md) |
| 0.39 | 1 | [Result](antd-result.md) |
| 0.39 | 1 | [Item](../huntabyte-bits-ui/docs-docs-src-lib-components-examples-command-raycast-item-item.md) |
| 0.39 | 1 | [PureList](antd-components-notification-purelist-purelist.md) |
| 0.39 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |

## Where these numbers came from

- Source: `components/timeline/Timeline.tsx`
- Read on 2026-12-02
- Fingerprint `ed73477336c1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
