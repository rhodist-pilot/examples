---
component: ant-design/ant-design#components/auto-complete/AutoComplete.tsx:RefAutoComplete
name: RefAutoComplete
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.86
dimensions:
  accessibility: 0.5
  api-design: 0.7667
  code-quality: 0.8915
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0.1429
  security: 1
  testing: 0.8308
  token-compliance: 1
  versioning: 1
findings: 17
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - pluralization
  - simple-functions
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/masonry/Masonry.tsx:Masonry
  - ant-design/ant-design#components/cascader/index.tsx:Cascader
  - ant-design/ant-design#components/select/index.tsx:Select
  - ant-design/ant-design#components/tree-select/index.tsx:TreeSelect
  - ant-design/ant-design#components/popover/index.tsx:Popover
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 3251a0038c69
---

# RefAutoComplete

[← all components](../../README.md) · 69.9 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title RefAutoComplete
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["RefAutoComplete"]{0.500, 1.000, 0.767, 0.143, 0.831, 0.500, 0.891, 1.000, 0.800, 0.143, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 5 | 77% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 83% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 7 of 8 | 89% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 14%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 3 of 3 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Empty state | Resilience & Error Handling | 0% | The component shows something meaningful when it has no data. | Handle the empty state explicitly. When data is absent, render something meaningful rather than a blank space. |
| Error containment | Resilience & Error Handling | 0% | A failure inside the component is contained there rather than breaking what surrounds it. | Implement error containment so a failure inside this component does not crash the parent tree. Catch the error and render a fallback state. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 48 runtime dependencies against a threshold of 3. |
| Input defaults | API Design | 0% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: dataSource, status, popupClassName, dropdownClassName, dropdownMatchSelectWidth, popupMatchSelectWidth, classNames, styles, dropdownRender, popupRender, dropdownStyle, onDropdownVisibleChange, onOpenChange, showSearch. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Missing optional inputs | Resilience & Error Handling | 29% | Every optional input can be left out without breaking the component. | Add defensive access for the 10 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, overflow, boundary. |
| Complexity | Code Quality | 55% | No function in the component is too complex to follow. | The most complex function scores 19 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Input count | API Design | 60% | The component takes few enough inputs to be understood at a glance. | The component takes 14 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## What the linter found

1 error from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/auto-complete/AutoComplete.tsx:238` | `react/exhaustive-deps` | error | React Hook useMemo has a missing dependency: 'customizeInput' |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 1 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Select  text from prop
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [Select](antd-select.md) | `../select` | 75.4 |

## How it compares

```mermaid
quadrantChart
    title RefAutoComplete
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    RefAutoComplete: [0.93, 0.50] radius: 8, color: #1a7f37
    Masonry: [0.82, 0.37]
    Cascader: [0.68, 0.54]
    Select: [0.49, 0.74]
    TreeSelect: [0.48, 0.68]
    Popover: [0.30, 0.68]
    Form.ErrorList: [0.10, 0.62]
    PureList · antd: [0.09, 0.51]
    ColorSteppers: [0.08, 0.10]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.35 | 1 | [Masonry](antd-masonry.md) |
| 0.36 | 1 | [Cascader](antd-cascader.md) |
| 0.38 | 1 | [Select](antd-select.md) |
| 0.38 | 1 | [TreeSelect](antd-treeselect.md) |
| 0.40 | 1 | [Popover](antd-popover.md) |
| 0.42 | 1 | [Form.ErrorList](antd-form-errorlist.md) |
| 0.42 | 1 | [PureList · antd](antd-components-notification-purelist-purelist.md) |
| 0.42 | 1 | [ColorSteppers](antd-colorsteppers.md) |
| 0.42 | 1 | [Listy](antd-listy.md) |
| 0.42 | 1 | [Table.Body](../leboncoin-spark-web/spark-ui-components-table-body.md) |
| 0.42 | 1 | [Anchor](antd-anchor.md) |
| 0.42 | 1 | [PureList · antd](antd-components-message-purelist-purelist.md) |
| 0.42 | 1 | [Dropdown](antd-dropdown.md) |
| 0.42 | 1 | [NzSelectClear](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectclear.md) |
| 0.43 | 1 | [ListItem](antd-components-upload-uploadlist-listitem-listitem.md) |
| 0.43 | 1 | [Steps](antd-components-steps-index-steps.md) |
| 0.43 | 1 | [BackTop](antd-components-back-top-index-backtop.md) |
| 0.43 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.43 | 1 | [Collapse](antd-collapse.md) |
| 0.43 | 1 | [Segmented](antd-segmented.md) |
| 0.43 | 1 | [Form.List](antd-form-list.md) |
| 0.44 | 1 | [CopyBtn](antd-copybtn.md) |
| 0.44 | 1 | [NgAntdColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-ngantdcolorblock.md) |
| 0.44 | 1 | [NzBadgeSup](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadgesup.md) |
| 0.44 | 1 | [PurePanel · antd](antd-components-float-button-purepanel-purepanel.md) |
| 0.44 | 1 | [CloseButton](../tailwindlabs-headlessui/headlessui-react-closebutton.md) |
| 0.44 | 1 | [SingleColorSlider](antd-singlecolorslider.md) |
| 0.44 | 1 | [Pagination](antd-pagination.md) |
| 0.44 | 1 | [Input.Password](antd-input-password.md) |
| 0.45 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.45 | 1 | [ButtonGroup](../leboncoin-spark-android/spark-catalog-buttongroup.md) |
| 0.45 | 1 | [NzSubMenuTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsubmenutitle.md) |
| 0.45 | 1 | [PurePanel · antd](antd-components-modal-purepanel-purepanel.md) |
| 0.45 | 1 | [NoFormStyle](antd-noformstyle.md) |
| 0.45 | 1 | [Image.PreviewGroup](antd-image-previewgroup.md) |
| 0.45 | 1 | [NzColorBlock](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcolorblock.md) |
| 0.45 | 1 | [OverrideProvider](antd-overrideprovider.md) |
| 0.45 | 1 | [Input.TextArea](antd-input-textarea.md) |
| 0.45 | 2 | [ColorAlphaInput](antd-coloralphainput.md), [ColorHexInput](antd-colorhexinput.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/auto-complete/AutoComplete.tsx`
- Read on 2026-12-02
- Fingerprint `3251a0038c69`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
