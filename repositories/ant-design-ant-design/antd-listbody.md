---
component: ant-design/ant-design#components/transfer/ListBody.tsx:ListBody
name: ListBody
repository: ant-design/ant-design
origin: written
owner: null
ownerSource: null
version: 6.7.2
score: 70.8
dimensions:
  accessibility: 0.5
  api-design: 1
  code-quality: 0.9251
  composition: 0.375
  dependencies: 1
  documentation: 0.1429
  i18n: 0.8
  performance: 0.5
  resilience: 0
  security: 1
  testing: 0.9077
  token-compliance: 1
  versioning: 1
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - empty-state-handling
  - error-containment
  - few-runtime-dependencies
  - input-documentation
  - keyboard-operability
  - pluralization
  - style-overrides
  - usage-examples
  - usage-guidance
similar:
  - ant-design/ant-design#components/tag/CheckableTagGroup.tsx:Tag.CheckableTagGroup
  - leboncoin/spark-ios#Demo/Sources/Core/Scene/Components/Components/AdaptativeStack/Illustration/AdaptativeStackIllustrationView.swift:AdaptativeStackIllustrationView
  - tailwindlabs/headlessui#playgrounds/react/page-examples/tabs/tabs-with-pure-tailwind.tsx:Home
  - acme/design-system#feature-swiftui-module/Sources/AcmeTag/TagList.swift:TagList
  - leboncoin/spark-web#packages/components/src/combobox/ComboboxSelectedItems.tsx:Combobox.SelectedItems
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 682582f114d9
---

# ListBody

[← all components](../../README.md) · 70.8 · react · ant-design/ant-design

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title ListBody
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["ListBody"]{0.500, 1.000, 1.000, 0.143, 0.908, 0.500, 0.925, 1.000, 0.800, 0.000, 0.375, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 of 2 · 1 could not be checked | 50%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 3 | 100% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 4 of 5 | 91% |
| Performance | 0.05 | 60% | 1 of 2 · 3 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 93% |
| Dependencies | 0.07 | 70% | 2 of 2 · 3 could not be checked | 100% |
| Internationalization | 0.04 | 50% | 1 of 2 | 80% |
| Resilience & Error Handling | 0.05 | 50% | 0 of 2 | 0%, below threshold |
| Composition & Integration | 0.05 | 50% | 1 of 3 | 38%, below threshold |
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
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: filteredItems, filteredRenderItems, selectedKeys. |
| Keyboard operability | Accessibility | 0% | Every interactive element can be operated from the keyboard. | Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. |
| Pluralization | Internationalization | 0% | Text about a count uses the plural rules of the reader's language. | Use a pluralization API rather than conditional string concatenation. Plural rules vary dramatically across languages and many have more than two forms. |
| Style overrides | Composition & Integration | 0% | A consumer can adjust the component's appearance without changing its source. | Provide a way for consumers to customize appearance without modifying the source — a class name input, a style input, CSS parts, or a theme override. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Edge-case tests | Testing | 40% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: null, overflow, boundary. |

## What the linter found

2 errors from the organization's lint rules, in this component's own code. The messages are the linter's own.

| Where | Rule | Level | Message |
| :--- | :--- | :--- | :--- |
| `components/transfer/ListBody.tsx:75` | `react/exhaustive-deps` | error | React Hook useEffect has a missing dependency: 'current' |
| `components/transfer/ListBody.tsx:75` | `react/set-state-in-effect` | error | Calling setState synchronously within an effect can trigger cascading renders |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

3 elements, nested 3 deep: 1 interactive, 1 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Fragment
└─ ul           text from i18n
   └─ ListItem  for each item
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (!) **ListItem** — Interactive, with no accessible name.
- (!) **ListItem** — Responds to pointer input but not to the keyboard.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| ListItem | `./ListItem` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title ListBody
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ListBody: [0.93, 0.50] radius: 8, color: #1a7f37
    Tag.CheckableTagGroup: [0.82, 0.48]
    AdaptativeStackIllustrationView: [0.68, 0.60]
    Home · playground-react: [0.60, 0.10]
    TagList: [0.58, 0.26]
    Combobox.SelectedItems: [0.38, 0.45]
    Home · playground-react: [0.27, 0.12]
    SingleContent: [0.17, 0.21]
    InternalTable: [0.08, 0.66]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.28 | 1 | [Tag.CheckableTagGroup](antd-tag-checkabletaggroup.md) |
| 0.29 | 1 | [AdaptativeStackIllustrationView](../leboncoin-spark-ios/sparkdemo-adaptativestackillustrationview.md) |
| 0.30 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-tabs-tabs-with-pure-tailwind-home.md) |
| 0.30 | 1 | [TagList](../acme-design-system/acmetag-taglist.md) |
| 0.31 | 1 | [Combobox.SelectedItems](../leboncoin-spark-web/spark-ui-components-combobox-selecteditems.md) |
| 0.32 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-switch-switch-with-pure-tailwind-50fa8f3c-home.md) |
| 0.33 | 1 | [SingleContent](../react-component-select/rc-component-select-singlecontent.md) |
| 0.33 | 1 | [InternalTable](antd-internaltable.md) |
| 0.34 | 2 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-page-examples-combobox-command-palette-with-groups-17ab59d5-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-command-palette-home.md) |
| 0.34 | 1 | [DataTable](../tusen-ai-naive-ui/naive-ui-datatable.md) |
| 0.34 | 1 | [NzMessageContainer](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzmessagecontainer.md) |
| 0.35 | 1 | [SidebarNavMainItems](../huntabyte-bits-ui/docs-sidebarnavmainitems.md) |
| 0.35 | 1 | [PanelPicker](antd-panelpicker.md) |
| 0.35 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-primitive-merge-page-page.md) |
| 0.35 | 1 | [RemoveScroll](../thekashey-react-remove-scroll/react-remove-scroll-dist-es2015-ui-removescroll.md) |
| 0.35 | 4 | [SliderDemoMultiple](../huntabyte-bits-ui/docs-sliderdemomultiple.md), [SliderDemoThumbLabels](../huntabyte-bits-ui/docs-sliderdemothumblabels.md), [SliderDemoTickLabels](../huntabyte-bits-ui/docs-sliderdemoticklabels.md), [SliderDemoTicks](../huntabyte-bits-ui/docs-sliderdemoticks.md) |
| 0.35 | 1 | [RadioGroupItemProvider](../radix-ui-primitives/radix-ui-react-radio-group-radiogroupitemprovider.md) |
| 0.35 | 1 | [SidebarNavItems](../huntabyte-bits-ui/docs-sidebarnavitems.md) |
| 0.35 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-examples-transitions-component-examples-dropdown-65b5fff2-home.md) |
| 0.36 | 1 | [RefOptionList](../react-component-select/rc-component-select-refoptionlist.md) |
| 0.36 | 1 | [TransitionChild](../tailwindlabs-headlessui/headlessui-react-transitionchild.md) |
| 0.36 | 1 | [Shell](../tailwindlabs-headlessui/playground-react-shell.md) |
| 0.36 | 1 | [App](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-react-hot-toast-app.md) |
| 0.36 | 3 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-combobox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-listbox-multi-select-home.md), [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-home.md) |
| 0.36 | 1 | [PurePanel](antd-components-tooltip-purepanel-purepanel.md) |
| 0.36 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-menu-with-framer-motion-home.md) |
| 0.36 | 1 | [Page · @repo/ssr-testing](../rhodist-pilot-primitives/repo-ssr-testing-apps-ssr-testing-app-visually-hidden-page-page.md) |
| 0.36 | 1 | [ContextMenuRapidTest](../sveltejs-kit/tests-contextmenurapidtest.md) |
| 0.36 | 1 | [Home · playground-react](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-menu-multiple-elements-home.md) |
| 0.36 | 1 | [ProgressBarContentViewDeprecated](../leboncoin-spark-ios/sparkcomponentprogressbar-progressbarcontentviewdeprecated.md) |
| 0.36 | 1 | [RatingDisplay.Stars](../leboncoin-spark-web/spark-ui-components-ratingdisplay-stars.md) |
| 0.36 | 1 | [RawPurePanel](antd-rawpurepanel.md) |
| 0.36 | 1 | [FileUploadComponentsView](../leboncoin-spark-ios/sparkdemo-fileuploadcomponentsview.md) |
| 0.36 | 1 | [Example](../tailwindlabs-headlessui/playground-react-playgrounds-react-page-examples-transitions-both-apis-example.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 4. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `components/transfer/ListBody.tsx`
- Read on 2026-12-02
- Fingerprint `682582f114d9`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
