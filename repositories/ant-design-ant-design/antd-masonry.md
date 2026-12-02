---
component: ant-design/ant-design#components/masonry/Masonry.tsx:Masonry
name: Masonry
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 66.94
dimensions:
  accessibility: null
  api-design: 0.8152
  code-quality: 0.8363
  composition: 0.75
  dependencies: 1
  documentation: 0.2143
  i18n: 0
  performance: 0.5
  resilience: 0.1667
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 18
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - lint-compliance
  - null-tolerance
  - pluralization
  - simple-functions
  - translatable-text
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/listy/index.tsx:Listy
  - ant-design/ant-design#components/auto-complete/AutoComplete.tsx:RefAutoComplete
  - leboncoin/spark-web#packages/components/src/table/TableBody.tsx:Table.Body
  - ant-design/ant-design#components/popover/index.tsx:Popover
  - ant-design/ant-design#components/notification/PureList.tsx:PureList
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 165ecda219ab
---

# Masonry

[← all components](../../README.md) · 66.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Masonry
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["Masonry"]{1.000, 0.815, 0.214, 0.569, 0.500, 0.836, 1.000, 0.000, 0.167, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 5 | 82% |
| Documentation | 0.10 | 70% | 1 of 6 | 21%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 6 of 8 | 84% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 0 of 2 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 17%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 0 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Input defaults | API Design | 9% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, disabled, overflow, boundary. |
| Input documentation | Documentation | 25% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: prefixCls, className, rootClassName, style, classNames, styles, items, itemRender, fresh. |
| Missing optional inputs | Resilience & Error Handling | 33% | Every optional input can be left out without breaking the component. | Add defensive access for the 8 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Lint violations | Code Quality | 55% | The component's code meets the organization's lint rules. | Fix the 3 lint error(s) and address the 0 warning(s). These are violations of the organization's own code standards. |
| Complexity | Code Quality | 60% | No function in the component is too complex to follow. | The most complex function scores 18 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |

## What the linter found

3 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/masonry/Masonry.tsx:210` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'collectItemSize' |
| `components/masonry/Masonry.tsx:217` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has a missing dependency: 'onLayoutChange' |
| `components/masonry/Masonry.tsx:229` | `react/exhaustive-deps` | error | React Hook useLayoutEffect has missing dependencies: 'onLayoutChange', 'items', and 'items.length' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
ResizeObserver
└─ div               1 styles
   └─ CSSMotionList  text from computed
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CSSMotionList | `@rc-component/motion` | _not audited_ |
| ResizeObserver | `@rc-component/resize-observer` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Masonry
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Masonry: [0.93, 0.50] radius: 8, color: #1a7f37
    Listy: [0.82, 0.65]
    RefAutoComplete: [0.82, 0.64]
    Table.Body: [0.57, 0.90]
    Popover: [0.45, 0.84]
    PureList · antd: [0.26, 0.65]
    Pagination: [0.19, 0.30]
    PureList · antd: [0.19, 0.44]
    Transfer.Operation: [0.08, 0.68]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [Listy](antd-listy.md) |
| 0.35 | 1 | [RefAutoComplete](antd-refautocomplete.md) |
| 0.35 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.35 | 1 | [Popover](antd-popover.md) |
| 0.36 | 1 | [PureList · antd](antd-components-notification-purelist-purelist.md) |
| 0.36 | 1 | [Pagination](antd-pagination.md) |
| 0.36 | 1 | [PureList · antd](antd-components-message-purelist-purelist.md) |
| 0.36 | 1 | [Transfer.Operation](antd-transfer-operation.md) |
| 0.36 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.37 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.37 | 1 | [NzBadgeSup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) |
| 0.37 | 1 | [Form.List](antd-form-list.md) |
| 0.38 | 1 | [Segmented](antd-segmented.md) |
| 0.38 | 1 | [App](antd-app.md) |
| 0.38 | 1 | [Row](antd-components-grid-row-row.md) |
| 0.39 | 1 | [PurePanel · antd](antd-components-float-button-purepanel-purepanel.md) |
| 0.39 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.39 | 1 | [StatusProvider](antd-statusprovider.md) |
| 0.39 | 1 | [Image.PreviewGroup](antd-image-previewgroup.md) |
| 0.39 | 1 | [DefaultLoadingIcon](antd-defaultloadingicon.md) |
| 0.39 | 1 | [Table.Header](../leboncoin-spark-web/spark-ui-components-table-header.md) |
| 0.39 | 1 | [ComboboxOptions](../tailwindlabs-headlessui/headlessui-react-comboboxoptions.md) |
| 0.39 | 1 | [Form](antd-form.md) |
| 0.40 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.40 | 1 | [Menu.Divider](antd-menu-divider.md) |
| 0.40 | 1 | [Progress](antd-components-image-progress-progress.md) |
| 0.40 | 1 | [DropdownEnum](../leboncoin-spark-android/spark-catalog-dropdownenum.md) |
| 0.40 | 1 | [Line](antd-line.md) |
| 0.40 | 1 | [NzTreeVirtualScrollView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreevirtualscrollview.md) |
| 0.40 | 1 | [TabsContent](../radix-ui-primitives/radix-ui-react-tabs-tabscontent.md) |
| 0.40 | 1 | [ColorPickerPanel](antd-colorpickerpanel.md) |
| 0.40 | 1 | [NgAntdColorPreset](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorpreset.md) |
| 0.40 | 1 | [Rate](antd-rate.md) |
| 0.40 | 1 | [SliderBubbleInput](../radix-ui-primitives/radix-ui-react-slider-sliderbubbleinput.md) |
| 0.40 | 1 | [NzCheckList](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzchecklist.md) |
| 0.40 | 1 | [Tooltip](antd-tooltip.md) |
| 0.40 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.40 | 1 | [Anchor](antd-anchor.md) |
| 0.40 | 1 | [ConfiguratorComponentsScreen](../leboncoin-spark-android/spark-catalog-configuratorcomponentsscreen.md) |
| 0.40 | 1 | [Form.Item](antd-form-item.md) |

## Where these numbers came from

- Source: `components/masonry/Masonry.tsx`
- Read on 2026-12-02
- Fingerprint `165ecda219ab`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
