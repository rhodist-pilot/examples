---
component: tusen-ai/naive-ui#src/button/src/Button.tsx:NButton
name: NButton
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 67.49
dimensions:
  accessibility: 1
  api-design: 0.7464
  code-quality: 0.6453
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.5
  resilience: 0.8462
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - semver-compliance
  - simple-functions
  - small-files
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/button/src/Button.tsx:XButton
  - tusen-ai/naive-ui#src/_internal/close/src/Close.tsx:Close
  - tusen-ai/naive-ui#src/_internal/icon/src/Icon.tsx:Icon
  - tusen-ai/naive-ui#src/tabs/src/TabsButton.tsx:TabsButton
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/tabs/tabs.ts:TabPanel
contract: 0.1.0
ir: 0.27.0
rhodist: source-10e23495b988
fingerprint: 1c92c87273df
---

# NButton

[← all components](../../README.md) · 67.5 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title NButton
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NButton"]{1.000, 1.000, 0.746, 0.143, 0.000, 0.500, 0.645, 1.000, 0.846, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 2 · 1 could not be checked | 100% |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 4 of 6 | 75% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 1 of 2 | 50%, below threshold |
| Code Quality | 0.08 | 70% | 4 of 6 | 65%, below threshold |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 85% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Input count | API Design | 0% | The component takes few enough inputs to be understood at a glance. | The component takes 26 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: color, textColor, text, block, loading, disabled, circle, size, ghost, round, secondary, tertiary, quaternary, strong, focusable, keyboard, tag, type, dashed, renderIcon, iconPlacement, attrType, bordered, onClick, nativeFocusBehavior, spinProps. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump; ref forwarding was added shipped as a patch bump; slot 'icon' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 108 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| File size | Code Quality | 37% | The component is small enough to read in one sitting. | The component is 677 lines against a 300 line budget. Extract sub-components, hooks, or utilities to keep each file focused. |
| Typed inputs | API Design | 69% | Every input declares its type. | Add types to every public input. Untyped: size, tag, type, renderIcon, iconPlacement, attrType, onClick, spinProps. |

### Not counted in the score

Your contract weighs these checks at zero, so they do not change this component's score. Rhodist's own contracts do that for the checks iOS and Android components can never be asked, so that scores compare across platforms. They are still worth fixing.

| Finding | Dimension | Score | How to fix it |
| :--- | :--- | ---: | :--- |
| Bundle size | Performance | 42% | Raw bundle is 66128 bytes against a 30720 byte budget. Remove unused code, replace heavy dependencies, or extract shared utilities. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** Each run asks GitHub's advisory database about every dependency by its published name and exact version. A dependency cannot be asked about when only a version range is known because nothing installed it, when it is pinned to a branch or a commit, or when its package manager has no advisories on GitHub, as with CocoaPods; and none can be when GitHub did not answer that run. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

5 elements, nested 2 deep: 0 interactive, 3 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
Component                   onBlur onKeyup onKeydown
├─ NFadeInExpandTransition
├─ NBaseWave                conditionally rendered
├─ div                      conditionally rendered  ·  aria-hidden="true"
└─ div                      conditionally rendered  ·  aria-hidden="true"
```

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NBaseWave | `../../_internal` | _not audited_ |
| NFadeInExpandTransition | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## What is built on it

Fixing this component improves these too. They do not affect this component's own score.

| Component | Score |
| :--- | ---: |
| [UploadFile](naive-ui-uploadfile.md) | 57.6 |
| [Panel](naive-ui-panel.md) | 58.4 |
| [DynamicInput](naive-ui-dynamicinput.md) | 59.0 |
| [FilterMenu](naive-ui-filtermenu.md) | 60.7 |
| [TransferHeader](naive-ui-src-transfer-src-transferheader-transferheader.md) | 61.5 |
| [Transfer](naive-ui-src-legacy-transfer-src-transfer-transfer.md) | 62.0 |
| [TabsButton](naive-ui-tabsbutton.md) | 63.0 |

## Measures the same as

Rhodist measured this component as identical to 1 other component, on everything it could read. That says they are built the same way, not that they do the same job, but it is usually worth a conversation.

| Component | Distance |
| :--- | ---: |
| [XButton](naive-ui-xbutton.md) | identical |

## How it compares

```mermaid
quadrantChart
    title NButton
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    NButton +1 identical: [0.93, 0.50] radius: 8, color: #1a7f37
    Close: [0.82, 0.57]
    Icon: [0.59, 0.41]
    TabsButton: [0.34, 0.40]
    TabPanel: [0.30, 0.87]
    DisclosureButton: [0.17, 0.90]
    PopoverPanel: [0.10, 0.73]
    Rect: [0.08, 0.51]
    WaTab: [0.08, 0.72]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.00 | 1 | [XButton](naive-ui-xbutton.md) |
| 0.34 | 1 | [Close](naive-ui-close.md) |
| 0.35 | 1 | [Icon](naive-ui-icon.md) |
| 0.36 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.36 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.37 | 1 | [DisclosureButton](../tailwindlabs-headlessui/headlessui-vue-disclosurebutton.md) |
| 0.37 | 1 | [PopoverPanel](../tailwindlabs-headlessui/headlessui-vue-popoverpanel.md) |
| 0.37 | 1 | [Rect](naive-ui-rect.md) |
| 0.37 | 1 | [WaTab](../shoelace-style-webawesome/awesome-me-webawesome-watab.md) |
| 0.38 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.38 | 1 | [ConfigProvider](naive-ui-configprovider.md) |
| 0.38 | 1 | [WaTabPanel](../shoelace-style-webawesome/awesome-me-webawesome-watabpanel.md) |
| 0.38 | 1 | [NSubmenu](naive-ui-nsubmenu.md) |
| 0.38 | 1 | [Time](naive-ui-time.md) |
| 0.38 | 1 | [Suffix](naive-ui-suffix.md) |
| 0.38 | 1 | [PopoverOverlay](../tailwindlabs-headlessui/headlessui-vue-popoveroverlay.md) |
| 0.39 | 1 | [Progress](naive-ui-progress.md) |
| 0.39 | 1 | [Button](../huntabyte-bits-ui/bits-ui-button.md) |
| 0.39 | 1 | [MenuButton](../tailwindlabs-headlessui/headlessui-vue-menubutton.md) |
| 0.39 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.40 | 1 | [PopoverButton](../tailwindlabs-headlessui/headlessui-vue-popoverbutton.md) |
| 0.40 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.40 | 1 | [ExpandTrigger](naive-ui-expandtrigger.md) |
| 0.40 | 1 | [BreadcrumbItem](naive-ui-breadcrumbitem.md) |
| 0.40 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.40 | 1 | [DialogOverlay](../tailwindlabs-headlessui/headlessui-vue-dialogoverlay.md) |
| 0.40 | 1 | [Text](naive-ui-text.md) |
| 0.40 | 1 | [NzAlertMarquee](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzalertmarquee.md) |
| 0.40 | 1 | [NzTabBody](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztabbody.md) |
| 0.40 | 1 | [LoadingBarProvider](naive-ui-loadingbarprovider.md) |
| 0.41 | 1 | [CollapseItemContent](naive-ui-collapseitemcontent.md) |
| 0.41 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.41 | 1 | [Line](naive-ui-line.md) |
| 0.41 | 1 | [Hidden](../tailwindlabs-headlessui/headlessui-vue-hidden.md) |
| 0.41 | 1 | [Empty](naive-ui-src-empty-src-empty-empty.md) |
| 0.41 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.41 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.41 | 1 | [DialogBackdrop](../tailwindlabs-headlessui/headlessui-vue-dialogbackdrop.md) |
| 0.41 | 1 | [ListboxButton](../tailwindlabs-headlessui/headlessui-vue-listboxbutton.md) |
| 0.41 | 1 | [ComboboxButton](../tailwindlabs-headlessui/headlessui-vue-comboboxbutton.md) |

## Where these numbers came from

- Source: `src/button/src/Button.tsx`
- Read on 2026-12-02
- Fingerprint `1c92c87273df`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
