---
component: NG-ZORRO/ng-zorro-antd#components/rate/rate-item.component.ts:NzRateItem
name: NzRateItem
repository: NG-ZORRO/ng-zorro-antd
origin: written
owner: "@simplejason"
ownerSource: codeowners
version: 22.2.1
score: 70.58
dimensions:
  accessibility: 0.3333
  api-design: 0.9333
  code-quality: 0.9375
  composition: 0.75
  dependencies: 1
  documentation: 0
  i18n: null
  performance: 0.8681
  resilience: 1
  security: 1
  testing: 0.5692
  token-compliance: 1
  versioning: 1
findings: 14
failing:
  - accessibility-tests
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - import-hygiene
  - input-documentation
  - keyboard-operability
  - semantic-elements
  - state-coverage
  - tree-shakability
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - NG-ZORRO/ng-zorro-antd#components/select/select-clear.component.ts:NzSelectClear
  - NG-ZORRO/ng-zorro-antd#components/color-picker/src/ng-antd-color-block.component.ts:NgAntdColorBlock
  - react-component/select#es/SelectInput/Content/SingleContent.js:SingleContent
  - ant-design/ant-design#components/color-picker/components/PanelPicker/index.tsx:PanelPicker
  - ant-design/ant-design#components/back-top/index.tsx:BackTop
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: e2cca3578ccd
---

# NzRateItem

[← all components](../../README.md) · 70.6 · angular · NG-ZORRO/ng-zorro-antd

**Owner:** [@simplejason](https://github.com/simplejason) · from CODEOWNERS

## How it scores

```mermaid
radar-beta
  title NzRateItem
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzRateItem"]{0.333, 1.000, 0.933, 0.000, 0.569, 0.868, 0.938, 1.000, 1.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 3 | 33%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 5 | 93% |
| Documentation | 0.10 | 70% | 0 of 6 | 0%, below threshold |
| Testing | 0.12 | 60% | 2 of 5 | 57%, below threshold |
| Performance | 0.05 | 60% | 4 of 5 | 87% |
| Code Quality | 0.08 | 70% | 6 of 7 | 94% |
| Dependencies | 0.07 | 70% | 3 of 3 · 2 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 100% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Accessibility tests | Testing | 0% | The component's tests assert that it is accessible. | Add tests that assert accessibility: run automated accessibility checks and query elements by their accessible role and name. |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: character, index, allowHalf, onItemHover, onItemClick. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |
| Tree-shakability | Performance | 33% | A consumer pays only for the parts of the component's package it uses. | A consumer cannot take only the parts of this package it uses: unused code can be dropped; importing it runs nothing. Publish it so the build can leave the rest behind. |
| Import hygiene | Code Quality | 50% | The component's imports form no cycle and reach no package's internals. | Replace the 1 deep import(s) with imports from package entry points, which survive internal restructuring. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 1 deep: 2 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div
div
nz-icon  conditionally
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (!) **div** — Interactive, with no accessible name.
- (!) **div** — Responds to pointer input but not to the keyboard.
- (!) **div** — \<div> is made interactive but has no role. A built-in element such as a button tells assistive technology what it is without one.
- (~) **nz-icon** — Rhodist could not tell what kind of element \<nz-icon> is.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title NzRateItem
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NzRateItem: [0.93, 0.50] radius: 8, color: #1a7f37
    NzSelectClear: [0.82, 0.45]
    NgAntdColorBlock: [0.65, 0.42]
    SingleContent: [0.34, 0.10]
    PanelPicker: [0.30, 0.13]
    BackTop: [0.27, 0.27]
    ColorHsbInput +1 tied: [0.16, 0.24]
    Searchbar: [0.08, 0.40]
    CarouselArrow: [0.08, 0.34]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.33 | 1 | [NzSelectClear](ng-zorro-antd-nzselectclear.md) |
| 0.34 | 1 | [NgAntdColorBlock](ng-zorro-antd-ngantdcolorblock.md) |
| 0.36 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.36 | 1 | [PanelPicker](../ant-design-ant-design/antd-panelpicker.md) |
| 0.36 | 1 | [BackTop](../ant-design-ant-design/antd-components-back-top-index-backtop.md) |
| 0.37 | 2 | [ColorHsbInput](../ant-design-ant-design/antd-colorhsbinput.md), [ColorRgbInput](../ant-design-ant-design/antd-colorrgbinput.md) |
| 0.37 | 1 | [Searchbar](ng-zorro-antd-searchbar.md) |
| 0.37 | 1 | [CarouselArrow](../tusen-ai-naive-ui/naive-ui-carouselarrow.md) |
| 0.38 | 1 | [ColorInput](../ant-design-ant-design/antd-colorinput.md) |
| 0.38 | 1 | [NMenuOption](../tusen-ai-naive-ui/naive-ui-nmenuoption.md) |
| 0.38 | 1 | [ActionButton](../ant-design-x/ant-design-x-actionbutton.md) |
| 0.38 | 1 | [Steps](../ant-design-ant-design/antd-components-steps-index-steps.md) |
| 0.38 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.38 | 1 | [FocusTrap](../tailwindlabs-headlessui/playground-vue-focustrap.md) |
| 0.39 | 1 | [IconButton](../leboncoin-spark-android/spark-adevinta-spark-components-image-avataraddonscope-d2f8bf03-iconbutton.md) |
| 0.39 | 1 | [OneTimePasswordFieldHiddenInput](../radix-ui-primitives/radix-ui-react-one-time-password-field-onetimepasswordfieldhiddeninput.md) |
| 0.39 | 2 | [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdicon-icon.md), [Icon · @ant-design/icons](../ant-design-ant-design-icons/ant-design-icons-es-components-antdiconlight-icon.md) |
| 0.39 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.39 | 1 | [Separator](../radix-ui-primitives/radix-ui-react-separator-separator.md) |
| 0.39 | 1 | [ScrollingList.SkipButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-skipbutton.md) |
| 0.39 | 1 | [PanelPresets](../ant-design-ant-design/antd-panelpresets.md) |
| 0.39 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.39 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.39 | 1 | [NzNotificationContainer](ng-zorro-antd-nznotificationcontainer.md) |
| 0.39 | 1 | [PickerButton](../ant-design-ant-design/antd-pickerbutton.md) |
| 0.39 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.39 | 1 | [HookModal](../ant-design-ant-design/antd-hookmodal.md) |
| 0.39 | 1 | [Empty](../tusen-ai-naive-ui/naive-ui-src-empty-src-empty-empty.md) |
| 0.40 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.40 | 2 | [ScrollingList.NextButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-nextbutton.md), [ScrollingList.PrevButton](../leboncoin-spark-web/spark-ui-components-scrollinglist-prevbutton.md) |
| 0.40 | 1 | [DropdownRenderOption](../tusen-ai-naive-ui/naive-ui-dropdownrenderoption.md) |
| 0.40 | 1 | [Col](../tusen-ai-naive-ui/naive-ui-col.md) |
| 0.40 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.40 | 1 | [NzTag](ng-zorro-antd-nztag.md) |
| 0.40 | 1 | [MenuDivider](../tusen-ai-naive-ui/naive-ui-menudivider.md) |
| 0.40 | 1 | [Picker](ng-zorro-antd-picker.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/rate/rate-item.component.ts`
- Read on 2026-12-02
- Fingerprint `e2cca3578ccd`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
