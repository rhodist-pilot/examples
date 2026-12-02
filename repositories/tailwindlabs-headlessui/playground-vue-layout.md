---
component: tailwindlabs/headlessui#playgrounds/vue/src/Layout.vue:Layout
name: Layout
repository: tailwindlabs/headlessui
origin: written
owner: null
ownerSource: null
version: 0.0.0
score: 62.72
dimensions:
  accessibility: null
  api-design: 1
  code-quality: 1
  composition: 1
  dependencies: 0.8639
  documentation: 0
  i18n: 0
  performance: 0.5
  resilience: null
  security: 1
  testing: 0
  token-compliance: 1
  versioning: null
findings: 10
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-runtime-dependencies
  - small-dependency-tree
  - state-coverage
  - test-existence
  - translatable-text
  - usage-examples
  - usage-guidance
similar:
  - tailwindlabs/headlessui#playgrounds/vue/src/components/portal/portal.vue:Portal
  - tailwindlabs/headlessui#playgrounds/react/app/layout-chrome.tsx:LayoutChrome
  - tailwindlabs/headlessui#playgrounds/vue/src/components/switch/switch.vue:Switch
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-countries.vue:ComboboxCountries
  - tailwindlabs/headlessui#playgrounds/vue/src/components/combobox/combobox-open-on-focus.vue:ComboboxOpenOnFocus
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: 8cddc6e246b5
---

# Layout

[← all components](../../README.md) · 62.7 · vue · tailwindlabs/headlessui

**Owner:** none declared. Name one in CODEOWNERS, or in `owners` in the contract.

## How it scores

```mermaid
radar-beta
  title Layout
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Composition & Integration"], a9["Security"]
  curve c["Layout"]{1.000, 1.000, 0.000, 0.000, 0.500, 1.000, 0.864, 0.000, 1.000, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | — | _did not apply_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 2 of 2 | 100% |
| Documentation | 0.10 | 70% | 0 of 5 | 0%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 · 2 could not be checked | 50%, below threshold |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 2 · 2 could not be checked | 86% |
| Internationalization | 0.04 | 50% | 0 of 1 | 0%, below threshold |
| Resilience & Error Handling | 0.05 | 50% | — | _did not apply_ |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | — | _did not apply_ |
| Security | 0.04 | 90% | 7 of 7 | 100% |

3 of 13 dimensions do not apply to this component. They are left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 10 runtime dependencies against a threshold of 3. |
| Documented states | Documentation | 0% | Every required state the component has is shown in its documentation. | Add examples for each state this component has. Missing: default. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Translatable text | Internationalization | 0% | Every piece of text the component shows can be translated. | Wrap the 1 hardcoded string(s) in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Dependency tree size | Dependencies | 59% | The packages a consumer inherits by depending on the component are few. | The resolved dependency tree contains 79 packages against a threshold of 30. Choose dependencies with smaller trees, or inline the specific functionality needed. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Build the component.** Size is measured by building the component, and that did not happen: the build failed, or Rhodist does not measure builds on this component's platform yet. Left out: Bundle size (Performance), Compressed bundle size (Performance).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

20 elements, nested 7 deep: 0 interactive, 0 shown only under a condition, and 1 place where it accepts other content. Read from the source code; the component was never run.

```text
div
├─ header
│  ├─ router-link
│  │  └─ svg
│  │     ├─ path
│  │     ├─ path
│  │     ├─ path
│  │     ├─ path
│  │     ├─ path
│  │     └─ defs
│  │        ├─ linearGradient
│  │        │  ├─ stop
│  │        │  └─ stop
│  │        └─ linearGradient
│  │           ├─ stop
│  │           └─ stop
│  └─ span                     name "(Vue)"
└─ main
   ├─ slot                     slot: default
   └─ KeyCaster
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **router-link** — Rhodist could not tell what kind of element \<router-link> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **path** — Rhodist could not tell what kind of element \<path> is.
- (~) **defs** — Rhodist could not tell what kind of element \<defs> is.
- (~) **linearGradient** — Rhodist could not tell what kind of element \<linearGradient> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (~) **linearGradient** — Rhodist could not tell what kind of element \<linearGradient> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (~) **stop** — Rhodist could not tell what kind of element \<stop> is.
- (i) **span** — Text written directly into the component, not through translation.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| [KeyCaster](playground-vue-keycaster.md) | `./KeyCaster.vue` | 67.4 |

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [App](playground-vue-app.md) | 56.4 |

## How it compares

```mermaid
quadrantChart
    title Layout
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Layout: [0.93, 0.50] radius: 8, color: #1a7f37
    Portal: [0.82, 0.53]
    LayoutChrome: [0.75, 0.10]
    Switch: [0.52, 0.52]
    ComboboxCountries +2 tied: [0.44, 0.33]
    MenuWithTransition: [0.36, 0.52]
    Menu: [0.36, 0.50]
    LogLoader: [0.14, 0.40]
    RefOptionList: [0.08, 0.80]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.23 | 1 | [Portal](playground-vue-portal.md) |
| 0.24 | 1 | [LayoutChrome](playground-react-layoutchrome.md) |
| 0.26 | 1 | [Switch](playground-vue-switch.md) |
| 0.27 | 3 | [ComboboxCountries](playground-vue-comboboxcountries.md), [ComboboxOpenOnFocus](playground-vue-comboboxopenonfocus.md), [ComboboxWithPureTailwind](playground-vue-comboboxwithpuretailwind.md) |
| 0.28 | 1 | [MenuWithTransition](playground-vue-menuwithtransition.md) |
| 0.28 | 1 | [Menu](playground-vue-menu.md) |
| 0.30 | 1 | [LogLoader](../tusen-ai-naive-ui/naive-ui-logloader.md) |
| 0.30 | 1 | [RefOptionList](../react-component-tree-select/rc-component-tree-select-refoptionlist.md) |
| 0.30 | 1 | [MenuWithTransitionAndPopper](playground-vue-menuwithtransitionandpopper.md) |
| 0.30 | 1 | [SimpleTabs](playground-vue-simpletabs.md) |
| 0.31 | 1 | [Message](../tusen-ai-naive-ui/naive-ui-message.md) |
| 0.31 | 1 | [Disclosure](playground-vue-disclosure.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-combobox-combobox-virtual-with-empty-states-460d9d65-home.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-playgrounds-react-page-examples-menu-menu-with-transition-home.md) |
| 0.31 | 1 | [Home · playground-react](playground-react-page-examples-menu-menu-with-transition-and-popper-c899d54f-home.md) |
| 0.31 | 1 | [CustomPortalContainer](../rhodist-pilot-primitives/repo-ssr-testing-customportalcontainer.md) |
| 0.31 | 1 | [ExampleMenu](playground-react-examplemenu.md) |
| 0.31 | 1 | [Listbox](playground-vue-listbox.md) |
| 0.31 | 2 | [Clipboard](../huntabyte-bits-ui/docs-clipboard.md), [Hammer](../huntabyte-bits-ui/docs-hammer.md) |
| 0.31 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-menu-multiple-elements-multipleelements.md) |
| 0.31 | 1 | [Field](../acme-design-system/fixture-feature-react-composition-field.md) |
| 0.31 | 1 | [TimelineItem](../tusen-ai-naive-ui/naive-ui-timelineitem.md) |
| 0.31 | 1 | [MultipleElements · playground-vue](playground-vue-playgrounds-vue-src-components-listbox-multiple-elements-multipleelements.md) |
| 0.31 | 2 | [Home · playground-react](playground-react-transitions-component-examples-nested-hidden-08af14cf-home.md), [Home · playground-react](playground-react-transitions-component-examples-nested-unmount-ebc5d21d-home.md) |
| 0.31 | 1 | [CollapseItem](../tusen-ai-naive-ui/naive-ui-collapseitem.md) |
| 0.31 | 1 | [NzListItemMetaAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzlistitemmetaavatar.md) |
| 0.32 | 1 | [CommandPalette](playground-vue-commandpalette.md) |
| 0.32 | 1 | [UploadFileList](../tusen-ai-naive-ui/naive-ui-uploadfilelist.md) |
| 0.32 | 1 | [ContentView](../leboncoin-spark-ios/spark-contentview.md) |
| 0.32 | 1 | [ContextMenuTrigger](../radix-ui-primitives/radix-ui-react-context-menu-contextmenutrigger.md) |
| 0.32 | 1 | [VirtualExample](playground-vue-virtualexample.md) |
| 0.32 | 1 | [A11yProgress](../leboncoin-spark-web/spark-a11yprogress.md) |
| 0.32 | 1 | [ColorIndicator](../tusen-ai-naive-ui/naive-ui-colorindicator.md) |
| 0.32 | 1 | [Monthrange](../tusen-ai-naive-ui/naive-ui-monthrange.md) |
| 0.32 | 1 | [CommandPaletteWithGroups](playground-vue-commandpalettewithgroups.md) |
| 0.32 | 1 | [SparkUIDivider](../leboncoin-spark-ios/spark-sparkuidivider.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 3. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `playgrounds/vue/src/Layout.vue`
- Read on 2026-12-02
- Fingerprint `8cddc6e246b5`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
