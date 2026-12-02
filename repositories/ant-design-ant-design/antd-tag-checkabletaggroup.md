---
component: ant-design/ant-design#components/tag/CheckableTagGroup.tsx:Tag.CheckableTagGroup
name: Tag.CheckableTagGroup
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 69.98
dimensions:
  accessibility: 0.5
  api-design: 0.8
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.8
  token-compliance: 1
  versioning: 1
findings: 15
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - keyboard-operability
  - null-tolerance
  - pluralization
  - usage-examples
  - usage-guidance
  - visual-regression-baseline
similar:
  - ant-design/ant-design#components/transfer/ListBody.tsx:ListBody
  - tailwindlabs/headlessui#playgrounds/react/page-examples/tabs/tabs-with-pure-tailwind.tsx:Home
  - mui/base-ui#select/popup/SelectPopup.mjs:SelectPopup
  - NG-ZORRO/ng-zorro-antd#components/message/message-container.component.ts:NzMessageContainer
  - tusen-ai/naive-ui#src/data-table/src/DataTable.tsx:DataTable
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: a8add48f409b
---

# Tag.CheckableTagGroup

[← all components](../../README.md) · 70.0 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Tag.CheckableTagGroup
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["Tag.CheckableTagGroup"]{0.500, 1.000, 0.800, 0.143, 0.800, 0.500, 1.000, 1.000, 0.800, 0.000, 0.750, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 4 | 80% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 3 of 5 | 80% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 3 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 2 of 2 | 100% |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: classNames, styles. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Missing optional inputs | Resilience & Error Handling | 0% | Every optional input can be left out without breaking the component. | Add defensive access for the 2 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Visual regression baseline | Testing | 0% | The component's tests keep a visual baseline that a change can be compared against. | Create a visual regression baseline so future changes can be compared against a known-good state. |
| Edge-case tests | Testing | 20% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, overflow, boundary. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

2 elements, nested 2 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div              text from i18n
└─ CheckableTag  text from prop  ·  for each item
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **CheckableTag** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| CheckableTag | `./CheckableTag` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title Tag.CheckableTagGroup
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Tag.CheckableTagGroup: [0.93, 0.50] radius: 8, color: #1a7f37
    ListBody: [0.82, 0.52]
    Home · playground-react: [0.48, 0.10]
    SelectPopup: [0.39, 0.24]
    NzMessageContainer: [0.17, 0.42]
    DataTable: [0.15, 0.38]
    Home · playground-react: [0.15, 0.12]
    SingleContent: [0.09, 0.21]
    Combobox.SelectedItems: [0.08, 0.46]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [ListBody](antd-listbody.md) |
| 0.31 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) |
| 0.32 | 1 | [SelectPopup](../mui-base-ui/base-ui-react-selectpopup.md) |
| 0.33 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.34 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.34 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |
| 0.34 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.34 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.34 | 1 | [Slider](antd-slider.md) |
| 0.35 | 1 | [ComboboxInput](../mui-base-ui/base-ui-react-comboboxinput.md) |
| 0.35 | 1 | [RatingDisplay.Stars](../leboncoin-spark-web/spark-ui-components-ratingdisplay-stars.md) |
| 0.35 | 2 | [MenuLabel](../radix-ui-primitives/radix-ui-react-menu-menulabel.md), [ProgressIndicator](../radix-ui-primitives/radix-ui-react-progress-progressindicator.md) |
| 0.35 | 1 | [Checkbox](antd-checkbox.md) |
| 0.36 | 1 | [Loader](../wobsoriano-svelte-sonner/svelte-sonner-loader.md) |
| 0.36 | 1 | [PurePanel](antd-components-message-purepanel-purepanel.md) |
| 0.36 | 1 | [NzNotificationContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nznotificationcontainer.md) |
| 0.36 | 1 | [NotificationContainer](../tusen-ai-naive-ui/naive-ui-notificationcontainer.md) |
| 0.36 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.36 | 1 | [PanelPicker](antd-panelpicker.md) |
| 0.36 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.36 | 1 | [MenuRadioItem](../radix-ui-primitives/radix-ui-react-menu-menuradioitem.md) |
| 0.36 | 1 | [MenuCheckboxItem](../radix-ui-primitives/radix-ui-react-menu-menucheckboxitem.md) |
| 0.36 | 1 | [PopoverButton](../tailwindlabs-headlessui/headlessui-react-popoverbutton.md) |
| 0.36 | 1 | [MainTable](../tusen-ai-naive-ui/naive-ui-maintable.md) |
| 0.36 | 1 | [Content](../react-component-notification/rc-component-notification-content.md) |
| 0.36 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.36 | 1 | [InternalTable](antd-internaltable.md) |
| 0.36 | 1 | [ToastViewport](../mui-base-ui/base-ui-react-toastviewport.md) |
| 0.37 | 1 | [AccordionItem](../radix-ui-primitives/radix-ui-react-accordion-accordionitem.md) |
| 0.37 | 1 | [FocusTrap](../tailwindlabs-headlessui/headlessui-react-focustrap.md) |
| 0.37 | 1 | [CascaderSubmenu](../tusen-ai-naive-ui/naive-ui-cascadersubmenu.md) |
| 0.37 | 1 | [ResponseBodyLine](../react-component-table/rc-component-table-responsebodyline.md) |
| 0.37 | 1 | [AccordionTrigger](../radix-ui-primitives/radix-ui-react-accordion-accordiontrigger.md) |
| 0.37 | 1 | [Looper](antd-looper.md) |
| 0.37 | 1 | [Listy](antd-listy.md) |
| 0.37 | 1 | [KeyCaster](../tailwindlabs-headlessui/playground-vue-keycaster.md) |
| 0.37 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.37 | 1 | [ForwardBubbleList](../ant-design-x/ant-design-x-forwardbubblelist.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/tag/CheckableTagGroup.tsx`
- Read on 2026-12-02
- Fingerprint `a8add48f409b`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
