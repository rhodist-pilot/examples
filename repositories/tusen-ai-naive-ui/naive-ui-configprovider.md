---
component: tusen-ai/naive-ui#src/config-provider/src/ConfigProvider.ts:ConfigProvider
name: ConfigProvider
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 58.98
dimensions:
  accessibility: null
  api-design: 0.3588
  code-quality: 0.8421
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 0.4211
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 15
failing:
  - changelog
  - component-description
  - edge-case-coverage
  - element-access
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - null-tolerance
  - semver-compliance
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/highlight/src/Highlight.tsx:Highlight
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/disclosure/disclosure.ts:DisclosurePanel
  - tusen-ai/naive-ui#src/cascader/src/CascaderSelectMenu.tsx:CascaderSelectMenu
  - tailwindlabs/headlessui#packages/@headlessui-vue/src/components/label/label.ts:Label
  - huntabyte/bits-ui#packages/bits-ui/src/lib/bits/utilities/popper-layer/popper-layer-force-mount.svelte:PopperLayerForceMount
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d480363f835a
---

# ConfigProvider

[← all components](../../README.md) · 59.0 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title ConfigProvider
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["ConfigProvider"]{1.000, 0.359, 0.143, 0.000, 0.818, 0.842, 1.000, 0.421, 1.000, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.10 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.16 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 1 of 5 | 36%, below threshold |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 7 of 8 | 84% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 0 of 1 | 42%, below threshold |
| Composition & Integration | 0.03 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Element access | API Design | 0% | A consumer can reach the component's underlying element to measure, focus or animate it. | Forward refs to the root element so consumers can measure it, focus it, or animate it. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: abstract, bordered, clsPrefix, locale, dateLocale, namespace, rtl, tag, hljs, katex, theme, themeOverrides, componentOptions, icons, breakpoints, preflightStyleDisabled, styleMountTarget, inlineThemeDisabled, as. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: slot 'default' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 32 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 10% | The component takes few enough inputs to be understood at a glance. | The component takes 19 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Typed inputs | API Design | 32% | Every input declares its type. | Add types to every public input. Untyped: bordered, locale, dateLocale, rtl, hljs, katex, theme, themeOverrides, componentOptions, icons, breakpoints, styleMountTarget, as. |
| Input defaults | API Design | 42% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |
| Missing optional inputs | Resilience & Error Handling | 42% | Every optional input can be left out without breaking the component. | Add defensive access for the 11 optional input(s) consumed without a guard — a null check, a default, or safe navigation. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

No elements. Rhodist read the component, and it renders nothing itself, like a provider or a component that only adds behavior.

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title ConfigProvider
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    ConfigProvider: [0.93, 0.50] radius: 8, color: #1a7f37
    Highlight: [0.82, 0.67]
    DisclosurePanel: [0.54, 0.88]
    CascaderSelectMenu: [0.48, 0.59]
    Label: [0.31, 0.90]
    PopperLayerForceMount: [0.29, 0.45]
    DescriptionsItem: [0.25, 0.63]
    FloatingLayerContent: [0.19, 0.53]
    AlertDialogContent: [0.08, 0.56]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.22 | 1 | [Highlight](naive-ui-highlight.md) |
| 0.24 | 1 | [DisclosurePanel](../tailwindlabs-headlessui/headlessui-vue-disclosurepanel.md) |
| 0.25 | 1 | [CascaderSelectMenu](naive-ui-cascaderselectmenu.md) |
| 0.26 | 1 | [Label](../tailwindlabs-headlessui/headlessui-vue-label.md) |
| 0.26 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.27 | 1 | [DescriptionsItem](naive-ui-descriptionsitem.md) |
| 0.27 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.28 | 1 | [AlertDialogContent](../huntabyte-bits-ui/bits-ui-alertdialogcontent.md) |
| 0.28 | 1 | [Time](naive-ui-time.md) |
| 0.28 | 1 | [DialogContent](../huntabyte-bits-ui/bits-ui-dialogcontent.md) |
| 0.29 | 1 | [NumberAnimation](naive-ui-numberanimation.md) |
| 0.29 | 1 | [Description](../tailwindlabs-headlessui/headlessui-vue-description.md) |
| 0.29 | 1 | [PopperLayerInner](../huntabyte-bits-ui/bits-ui-popperlayerinner.md) |
| 0.29 | 1 | [NavigationMenuContentImpl](../huntabyte-bits-ui/bits-ui-navigationmenucontentimpl.md) |
| 0.29 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.29 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.29 | 1 | [TooltipProvider](../huntabyte-bits-ui/bits-ui-tooltipprovider.md) |
| 0.29 | 1 | [PopperLayer](../huntabyte-bits-ui/bits-ui-popperlayer.md) |
| 0.29 | 1 | [NDialogProvider](naive-ui-ndialogprovider.md) |
| 0.29 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.29 | 1 | [Space](naive-ui-space.md) |
| 0.29 | 1 | [RenderFilter](naive-ui-renderfilter.md) |
| 0.29 | 1 | [ForcePortalRoot](../tailwindlabs-headlessui/headlessui-vue-forceportalroot.md) |
| 0.29 | 1 | [DialogTitle](../tailwindlabs-headlessui/headlessui-vue-dialogtitle.md) |
| 0.30 | 1 | [PortalGroup](../tailwindlabs-headlessui/headlessui-vue-portalgroup.md) |
| 0.30 | 1 | [Code](naive-ui-code.md) |
| 0.30 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.31 | 2 | [MenubarContent](../huntabyte-bits-ui/bits-ui-menubarcontent.md), [MenubarContentStatic](../huntabyte-bits-ui/bits-ui-menubarcontentstatic.md) |
| 0.31 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.31 | 1 | [MessageProvider](naive-ui-messageprovider.md) |
| 0.31 | 2 | [SelectGroupHeader](naive-ui-selectgroupheader.md), [SelectOption](naive-ui-selectoption.md) |
| 0.31 | 2 | [RadioLabel](../leboncoin-spark-web/spark-ui-components-radiolabel.md), [SwitchLabel](../leboncoin-spark-web/spark-ui-components-switchlabel.md) |
| 0.31 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.31 | 1 | [DateField](../huntabyte-bits-ui/bits-ui-datefield.md) |
| 0.31 | 1 | [PanelCol](naive-ui-panelcol.md) |
| 0.32 | 1 | [AcmeFormElement](../acme-design-system/fixture-feature-lit-base-class-acmeformelement.md) |
| 0.32 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/config-provider/src/ConfigProvider.ts`
- Read on 2026-12-02
- Fingerprint `d480363f835a`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
