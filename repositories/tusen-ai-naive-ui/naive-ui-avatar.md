---
component: tusen-ai/naive-ui#src/avatar/src/Avatar.tsx:Avatar
name: Avatar
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 62.24
dimensions:
  accessibility: null
  api-design: 0.7103
  code-quality: 0.8333
  composition: 1
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.71
  resilience: 0.6
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.2222
findings: 14
failing:
  - changelog
  - component-description
  - deprecation-hygiene
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-defaults
  - input-documentation
  - semver-compliance
  - simple-functions
  - test-existence
  - typed-inputs
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/code/src/Code.tsx:Code
  - tusen-ai/naive-ui#src/image/src/Image.tsx:Image
  - tusen-ai/naive-ui#src/typography/src/text.tsx:Text
  - tusen-ai/naive-ui#src/gradient-text/src/GradientText.tsx:GradientText
  - tusen-ai/naive-ui#src/tree/src/TreeNodeCheckbox.tsx:TreeNodeCheckbox
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: d4e01f7ff64e
---

# Avatar

[← all components](../../README.md) · 62.2 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title Avatar
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Versioning & Stability"], a10["Security"]
  curve c["Avatar"]{1.000, 0.710, 0.143, 0.000, 0.710, 0.833, 1.000, 0.600, 1.000, 0.222, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 1 could not be checked | _could not be checked_ |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 3 of 6 | 71% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 71% |
| Code Quality | 0.08 | 70% | 7 of 8 | 83% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 1 | 60% |
| Composition & Integration | 0.05 | 50% | 3 of 3 | 100% |
| Versioning & Stability | 0.03 | 50% | 1 of 3 | 22%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

1 of 13 dimensions could not be checked by this audit, so they are left out rather than scored zero. That is a gap in the audit, not a problem with the component. "Could not be checked" below says what was missing.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Deprecations | Versioning & Stability | 0% | Every deprecated input is marked as deprecated and says what to use instead. | Annotate deprecated inputs and include migration guidance naming what to use instead: color. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: size, src, circle, objectFit, round, bordered, onError, fallbackSrc, intersectionObserverOptions, lazy, onLoad, renderPlaceholder, renderFallback, imgProps, color. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump; slot 'placeholder' was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Complexity | Code Quality | 0% | No function in the component is too complex to follow. | The most complex function scores 33 against a threshold of 10. Extract conditions into named helpers, or decompose the function. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Typed inputs | API Design | 47% | Every input declares its type. | Add types to every public input. Untyped: size, objectFit, onError, intersectionObserverOptions, onLoad, renderPlaceholder, renderFallback, imgProps. |
| Input count | API Design | 50% | The component takes few enough inputs to be understood at a glance. | The component takes 15 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |
| Input defaults | API Design | 54% | Every optional input has a default value. | Provide sensible defaults for optional inputs so consumers configure only what they need to change. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

1 element, nested 1 deep: 0 interactive, 0 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
span
```

## What it is built on

This component renders no other component.

## How it compares

```mermaid
quadrantChart
    title Avatar
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    Avatar: [0.93, 0.50] radius: 8, color: #1a7f37
    Code: [0.82, 0.74]
    Image: [0.53, 0.40]
    Text: [0.21, 0.79]
    GradientText: [0.18, 0.38]
    TreeNodeCheckbox: [0.15, 0.75]
    Time: [0.15, 0.83]
    LogLine: [0.09, 0.90]
    Highlight: [0.08, 0.84]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.27 | 1 | [Code](naive-ui-code.md) |
| 0.30 | 1 | [Image](naive-ui-image.md) |
| 0.33 | 1 | [Text](naive-ui-text.md) |
| 0.33 | 1 | [GradientText](naive-ui-gradienttext.md) |
| 0.33 | 1 | [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) |
| 0.33 | 1 | [Time](naive-ui-time.md) |
| 0.34 | 1 | [LogLine](naive-ui-logline.md) |
| 0.34 | 1 | [Highlight](naive-ui-highlight.md) |
| 0.34 | 1 | [NzHighlight](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzhighlight.md) |
| 0.34 | 1 | [Space](naive-ui-space.md) |
| 0.35 | 1 | [Spin](naive-ui-spin.md) |
| 0.35 | 1 | [Blockquote](naive-ui-blockquote.md) |
| 0.35 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.35 | 1 | [ConfigProvider](naive-ui-configprovider.md) |
| 0.35 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.35 | 1 | [FormItem](naive-ui-formitem.md) |
| 0.35 | 2 | [NzSkeletonElementAvatar](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementavatar.md), [NzSkeletonElementButton](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementbutton.md) |
| 0.35 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.35 | 1 | [DropdownOption](naive-ui-dropdownoption.md) |
| 0.36 | 1 | [NzSkeletonElementInput](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzskeletonelementinput.md) |
| 0.36 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.36 | 1 | [PopperLayerForceMount](../huntabyte-bits-ui/bits-ui-popperlayerforcemount.md) |
| 0.36 | 1 | [NScrollbar](naive-ui-nscrollbar.md) |
| 0.36 | 1 | [CascaderSelectMenu](naive-ui-cascaderselectmenu.md) |
| 0.36 | 1 | [P](naive-ui-p.md) |
| 0.36 | 1 | [Watermark](naive-ui-watermark.md) |
| 0.36 | 2 | [DialogDescription](../radix-ui-primitives/radix-ui-react-dialog-dialogdescription.md), [PopoverDescription](../radix-ui-primitives/radix-ui-react-popover-popoverdescription.md) |
| 0.37 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.37 | 1 | [FloatingLayerContent](../huntabyte-bits-ui/bits-ui-floatinglayercontent.md) |
| 0.37 | 1 | [AvatarFallback](../radix-ui-primitives/radix-ui-react-avatar-avatarfallback.md) |
| 0.37 | 1 | [PopoverBody](naive-ui-popoverbody.md) |
| 0.37 | 1 | [NzFilterTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzfiltertrigger.md) |
| 0.37 | 1 | [SlotMachineNumber](naive-ui-slotmachinenumber.md) |
| 0.37 | 1 | [DirectionProbe](../sveltejs-kit/tests-directionprobe.md) |
| 0.37 | 1 | [Flex](naive-ui-flex.md) |
| 0.37 | 1 | [TreeNodeContent](naive-ui-treenodecontent.md) |
| 0.37 | 1 | [AlertDialogContent](../huntabyte-bits-ui/bits-ui-alertdialogcontent.md) |
| 0.37 | 1 | [DialogContent](../huntabyte-bits-ui/bits-ui-dialogcontent.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/avatar/src/Avatar.tsx`
- Read on 2026-12-02
- Fingerprint `d4e01f7ff64e`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
