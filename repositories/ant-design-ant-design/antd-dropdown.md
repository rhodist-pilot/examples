---
component: ant-design/ant-design#components/dropdown/dropdown.tsx:Dropdown
name: Dropdown
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 71.01
dimensions:
  accessibility: null
  api-design: 0.7067
  code-quality: 0.8035
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.1965
  security: 1
  testing: 0.6462
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - accessibility-tests
  - changelog
  - component-description
  - controlled-uncontrolled-support
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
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
  - ant-design/ant-design#components/anchor/Anchor.tsx:Anchor
  - ant-design/ant-design#components/collapse/Collapse.tsx:Collapse
  - ant-design/ant-design#components/cascader/index.tsx:Cascader
  - ant-design/ant-design#components/tree-select/index.tsx:TreeSelect
  - ant-design/ant-design#components/timeline/Timeline.tsx:Timeline
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: ef8492d09dd8
---

# Dropdown

[← all components](../../README.md) · 71.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Dropdown
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Dropdown"]{1.000, 0.707, 0.143, 0.646, 0.500, 0.803, 1.000, 0.800, 0.197, 1.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 7 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 65% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 80% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 20%, below threshold |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 28 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles, menu, autoFocus, arrow, trigger, dropdownRender, popupRender, onOpenChange, open, disabled, destroyPopupOnHide, destroyOnHidden, align, getPopupContainer, prefixCls, className, rootClassName, transitionName, placement, overlayClassName, overlayStyle, forceRender, mouseEnterDelay, mouseLeaveDelay, openClassName, children, autoAdjustOverflow. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Complexity | Code Quality | 15% | No function in the component is too complex to follow. | The most complex function scores 27 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input defaults | API Design | 15% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Missing optional inputs | Resilience & Error Handling | 39% | Every optional input can be left out without breaking the component. | Add defensive access for the 17 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Controlled and uncontrolled state | API Design | 50% | A stateful component can be driven by its consumer, or left to manage its own state from an initial value. | Support both usage patterns: controlled, where the consumer owns state via a value input and a change event, and uncontrolled, where the component owns it from an optional initial value. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 2 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
RcDropdown  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| RcDropdown | `@rc-component/dropdown` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [FilterDropdown](antd-filterdropdown.md) | 50.0 |
| [ThemeEditor](../ant-design-antd-token-previewer/antd-token-previewer-themeeditor.md) | 60.8 |
| [Dropdown.Button](antd-dropdown-button.md) | 75.3 |

## How it compares

```mermaid
quadrantChart
    title Dropdown
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Dropdown: [0.93, 0.50] radius: 8, color: #1a7f37
    Anchor: [0.82, 0.27]
    Collapse: [0.67, 0.74]
    Cascader: [0.42, 0.49]
    TreeSelect: [0.32, 0.63]
    Timeline: [0.14, 0.10]
    Tree: [0.13, 0.66]
    List.Item: [0.10, 0.55]
    Watermark: [0.08, 0.44]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Anchor](antd-anchor.md) |
| 0.32 | 1 | [Collapse](antd-collapse.md) |
| 0.35 | 1 | [Cascader](antd-cascader.md) |
| 0.37 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.39 | 1 | [Timeline](antd-timeline.md) |
| 0.39 | 1 | [Tree](antd-tree.md) |
| 0.39 | 1 | [List.Item](antd-list-item.md) |
| 0.40 | 1 | [Watermark](antd-watermark.md) |
| 0.40 | 1 | [BackTop](antd-components-float-button-backtop-backtop.md) |
| 0.41 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.41 | 1 | [CollapsePanel](antd-collapsepanel.md) |
| 0.41 | 1 | [InputNumber](antd-inputnumber.md) |
| 0.41 | 1 | [BorderBeam](antd-borderbeam.md) |
| 0.41 | 1 | [Tag](antd-tag.md) |
| 0.42 | 1 | [Masonry](antd-masonry.md) |
| 0.42 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.42 | 1 | [FileUploadButton](../leboncoin-spark-android/spark-fileuploadbutton.md) |
| 0.42 | 1 | [Badge](antd-badge.md) |
| 0.43 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.43 | 1 | [Breadcrumb](antd-breadcrumb.md) |
| 0.43 | 1 | [Form](antd-form.md) |
| 0.43 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.43 | 1 | [Carousel](antd-carousel.md) |
| 0.43 | 1 | [Pagination](antd-pagination.md) |
| 0.43 | 1 | [ScrollNumber](antd-scrollnumber.md) |
| 0.43 | 1 | [Form.Item](antd-form-item.md) |
| 0.44 | 1 | [Form.List](antd-form-list.md) |
| 0.44 | 1 | [Progress](antd-components-progress-progress-progress.md) |
| 0.44 | 1 | [FloatButton](antd-floatbutton.md) |
| 0.44 | 1 | [Circular](../leboncoin-spark-android/spark-circular.md) |
| 0.44 | 1 | [Card](antd-card.md) |
| 0.44 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.44 | 1 | [NzCheckList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) |
| 0.44 | 1 | [FileUploadSingleButton](../leboncoin-spark-android/spark-fileuploadsinglebutton.md) |
| 0.44 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.44 | 1 | [Space](antd-space.md) |
| 0.44 | 1 | [Spin](antd-spin.md) |
| 0.44 | 1 | [Indicator](antd-indicator.md) |
| 0.44 | 1 | [StepperForm](../leboncoin-spark-android/spark-stepperform.md) |
| 0.44 | 1 | [Breadcrumb.Item](antd-breadcrumb-item.md) |

## Where these numbers came from

- Source: `components/dropdown/dropdown.tsx`
- Read on 2026-12-02
- Fingerprint `ef8492d09dd8`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
