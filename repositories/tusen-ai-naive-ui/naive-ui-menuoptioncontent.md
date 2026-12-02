---
component: tusen-ai/naive-ui#src/menu/src/MenuOptionContent.tsx:MenuOptionContent
name: MenuOptionContent
repository: tusen-ai/naive-ui
origin: written
owner: 07akioni
ownerSource: manifest
version: 2.45.3
score: 65.05
dimensions:
  accessibility: 0.6667
  api-design: 0.8404
  code-quality: 1
  composition: 0.75
  dependencies: 1
  documentation: 0.1429
  i18n: null
  performance: 0.8182
  resilience: 0.5555
  security: 1
  testing: 0
  token-compliance: 1
  versioning: 0.3333
findings: 13
failing:
  - changelog
  - component-description
  - composed-content
  - edge-case-coverage
  - few-inputs
  - few-runtime-dependencies
  - input-documentation
  - required-input-defaults
  - semantic-elements
  - semver-compliance
  - test-existence
  - usage-examples
  - usage-guidance
similar:
  - tusen-ai/naive-ui#src/progress/src/Line.tsx:Line
  - tusen-ai/naive-ui#src/drawer/src/DrawerContent.tsx:DrawerContent
  - NG-ZORRO/ng-zorro-antd#components/tree/tree-node-title.component.ts:NzTreeNodeTitle
  - tusen-ai/naive-ui#src/space/src/Space.tsx:Space
  - tusen-ai/naive-ui#src/progress/src/Circle.tsx:Circle
contract: 0.1.0
ir: 0.25.0
rhodist: source-815389b57d6c
fingerprint: bc26df0ec8b1
---

# MenuOptionContent

[← all components](../../README.md) · 65.0 · vue · tusen-ai/naive-ui

**Author:** `07akioni` · from the package manifest. No owner is declared, so this is who wrote it.

## How it scores

```mermaid
radar-beta
  title MenuOptionContent
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["MenuOptionContent"]{0.667, 1.000, 0.840, 0.143, 0.000, 0.818, 1.000, 1.000, 0.555, 0.750, 0.333, 1.000}
  max 1
  min 0
  showLegend false
```

| Dimension | Weight | Threshold | Checks passed | Score |
| :--- | ---: | ---: | ---: | ---: |
| Accessibility | 0.15 | 80% | 2 of 3 · 1 could not be checked | 67%, below threshold |
| Design Token Compliance | 0.12 | 60% | 1 of 1 | 100% |
| API Design | 0.10 | 70% | 5 of 6 | 84% |
| Documentation | 0.10 | 70% | 1 of 6 | 14%, below threshold |
| Testing | 0.12 | 60% | 0 of 2 | 0%, below threshold |
| Performance | 0.05 | 60% | 3 of 4 · 1 could not be checked | 82% |
| Code Quality | 0.08 | 70% | 8 of 8 | 100% |
| Dependencies | 0.07 | 70% | 1 of 1 · 4 could not be checked | 100% |
| Internationalization | 0.04 | 50% | — | _did not apply_ |
| Resilience & Error Handling | 0.05 | 50% | 1 of 2 | 56% |
| Composition & Integration | 0.05 | 50% | 2 of 3 | 75% |
| Versioning & Stability | 0.03 | 50% | 1 of 2 | 33%, below threshold |
| Security | 0.04 | 90% | 7 of 7 | 100% |

1 of 13 dimensions does not apply to this component. It is left out rather than scored zero, so the score above is the weighted average of the rest.

## What to do

| Finding | Dimension | Score | Expected | How to fix it |
| :--- | :--- | ---: | :--- | :--- |
| Changelog | Documentation | 0% | The component's package keeps a changelog of what changed in each version. | Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. |
| Component description | Documentation | 0% | The component is described in at least `minWords` words: what it does, when to use it, and how it fits in the system. | Add a description explaining what this component does, when to use it, and how it fits in the system. |
| Composed content | Composition & Integration | 0% | A consumer can put their own content inside the component. | Accept composed content so consumers can customize the component's interior without forking it. |
| Edge-case tests | Testing | 0% | The component is tested against every edge case the organization names. | Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. |
| Runtime dependencies | Performance | 0% | The component depends on few packages at run time. | The component declares 18 runtime dependencies against a threshold of 3. |
| Input documentation | Documentation | 0% | Every input is documented: what it controls, which values are valid, and what happens by default. | Document each input with what it controls, which values are valid, and what happens by default. Undocumented: collapsed, disabled, title, icon, extra, showArrow, childActive, hover, paddingLeft, selected, maxIconSize, activeIconSize, iconMarginRight, clsPrefix, onClick, tmNode, isEllipsisPlaceholder. |
| Missing required inputs | Resilience & Error Handling | 0% | A required input that no declared type enforces degrades visibly when it is missing, rather than failing. | Add fallback behavior for the untyped required input(s) 'tmNode', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. |
| Semantic elements | Accessibility | 0% | Each structural element is the element the platform provides for its purpose, not a generic container annotated to act like one. | Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. |
| Semantic versioning | Versioning & Stability | 0% | Each release's version number says what kind of change it made to the component's interface. | Follow semantic versioning: ref forwarding was added shipped as a patch bump. Breaking changes require a major bump so consumers can update safely. |
| Tests exist | Testing | 0% | The component has tests. | Create a test file for this component. Untested components cannot be confidently maintained or refactored. |
| Usage examples | Documentation | 0% | The component's documentation shows it in use in at least `requiredCount` examples. | Add usage examples showing common configurations — 0 of 3 found. |
| Usage guidance | Documentation | 0% | The component's package says when to use its components, and when not to. | Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. |
| Input count | API Design | 30% | The component takes few enough inputs to be understood at a glance. | The component takes 17 inputs against an ideal maximum of 10. Split the component into smaller ones, or group related inputs into one, so each component takes fewer. |

## Could not be checked

The audit could not do everything these checks need, so they are left out of the score, neither passed nor failed. The component may or may not meet them.

- **Find where attributes set on it go.** Rhodist could not tell which element gets an attribute set on this component, such as a label. On iOS and Android, Rhodist does not yet work out how views are grouped for accessibility. On the web, this happens when the markup is built in code, or when the component passes its props on to something else. Left out: Labels from the page (Accessibility).
- **Read the installed dependencies.** The dependencies were not installed where Rhodist could read them, or the platform compiles them into the app, which Rhodist does not build. Rhodist installs each repository's dependencies from its lockfile, and a repository whose install fails is still checked on its own code. Left out: Dependency weight (Performance).
- **Read everything its dependencies bring in.** Rhodist reads everything a component's dependencies bring in from the repository's lockfile, and there was no lockfile it could read. Left out: Dependency tree size (Dependencies).
- **Check peer dependency versions.** A package does not install its own peer dependencies, so they can only be checked in a project that uses the package and installs them. Left out: Peer dependencies (Dependencies).
- **Look up security advisories.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine. Left out: Known vulnerabilities (Dependencies).
- **Look up the newest published versions.** The audit does not contact package registries, so a score never depends on what a registry said that day. `rhodist compile --allow-network` looks them up on your own machine for npm packages. Rhodist does not look up newer versions of Swift or Gradle dependencies yet. Left out: Dependency freshness (Dependencies).

## What it renders

7 elements, nested 4 deep: 0 interactive, 5 shown only under a condition, and 0 places where it accepts other content. Read from the source code; the component was never run.

```text
div                      role="none"
├─ div                   conditionally rendered  ·  role="none"
├─ div                   role="none"
│  ├─ tmNode.rawNode     conditionally rendered
│  └─ span               conditionally rendered
│     └─ tmNode.rawNode  conditionally rendered
└─ NBaseIcon             conditionally rendered
```

**Notes on these elements.** Each is a fact about that element, not a check's verdict on the component.

- (~) **tmNode.rawNode** — Rhodist could not tell what kind of element \<tmNode.rawNode> is.
- (~) **tmNode.rawNode** — Rhodist could not tell what kind of element \<tmNode.rawNode> is.

## What it is built on

| Component | From | Score |
| :--- | :--- | ---: |
| NBaseIcon | `../../_internal` | _not audited_ |

A component with no score is one this audit has not seen: from a package the organization did not install, or from a repository the audit does not cover.

## How it compares

```mermaid
quadrantChart
    title MenuOptionContent
    x-axis Less similar --> More similar
    y-axis Low quality --> High quality
    MenuOptionContent: [0.93, 0.50] radius: 8, color: #1a7f37
    Line: [0.82, 0.53]
    DrawerContent: [0.66, 0.49]
    NzTreeNodeTitle: [0.51, 0.90]
    Space: [0.44, 0.52]
    Circle: [0.43, 0.58]
    Flex: [0.23, 0.61]
    MultipleCircle: [0.10, 0.66]
    Progress: [0.08, 0.40]
```

**Positions compare the components on this chart with each other**, not with the whole organization. Further right is more like this component. The horizontal line is this component's own score: above it scores higher, below it scores lower. The table below has the exact distances.

The chart shows only the closest components, so the labels stay readable. The table below lists more.

### Closest matches

| Distance | Components | Which |
| ---: | ---: | :--- |
| 0.30 | 1 | [Line](naive-ui-line.md) |
| 0.31 | 1 | [DrawerContent](naive-ui-drawercontent.md) |
| 0.32 | 1 | [NzTreeNodeTitle](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodetitle.md) |
| 0.33 | 1 | [Space](naive-ui-space.md) |
| 0.33 | 1 | [Circle](naive-ui-circle.md) |
| 0.35 | 1 | [Flex](naive-ui-flex.md) |
| 0.36 | 1 | [MultipleCircle](naive-ui-multiplecircle.md) |
| 0.36 | 1 | [Progress](naive-ui-progress.md) |
| 0.36 | 1 | [Close](naive-ui-close.md) |
| 0.37 | 1 | [NzCascaderOption](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzcascaderoption.md) |
| 0.37 | 1 | [TreeNodeSwitcher](naive-ui-treenodeswitcher.md) |
| 0.37 | 1 | [Code](naive-ui-code.md) |
| 0.37 | 1 | [TabsButton](naive-ui-tabsbutton.md) |
| 0.38 | 1 | [WaQrCode](../shoelace-style-webawesome/awesome-me-webawesome-waqrcode.md) |
| 0.38 | 1 | [DrawerBodyWrapper](naive-ui-drawerbodywrapper.md) |
| 0.38 | 1 | [BreadcrumbItem](naive-ui-breadcrumbitem.md) |
| 0.38 | 1 | [TreeNodeCheckbox](naive-ui-treenodecheckbox.md) |
| 0.38 | 2 | [NzSliderMarks](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzslidermarks.md), [NzSliderStep](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsliderstep.md) |
| 0.38 | 1 | [NzTreeNodeBuiltinCheckbox](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nztreenodebuiltincheckbox.md) |
| 0.39 | 1 | [TransferList](naive-ui-src-legacy-transfer-src-transferlist-transferlist.md) |
| 0.39 | 1 | [NzImageView](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzimageview.md) |
| 0.39 | 1 | [Cell](naive-ui-cell.md) |
| 0.39 | 1 | [AvatarGroup](naive-ui-src-avatar-group-src-avatargroup-avatargroup.md) |
| 0.39 | 1 | [DropdownMenu](naive-ui-dropdownmenu.md) |
| 0.39 | 1 | [Skeleton](naive-ui-skeleton.md) |
| 0.39 | 1 | [NotificationProvider](naive-ui-notificationprovider.md) |
| 0.39 | 1 | [TreeNodeContent](naive-ui-treenodecontent.md) |
| 0.39 | 1 | [TabPanel](../tailwindlabs-headlessui/headlessui-vue-tabpanel.md) |
| 0.39 | 1 | [NzSelectItem](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzselectitem.md) |
| 0.40 | 1 | [Time](naive-ui-time.md) |
| 0.40 | 1 | [NzFormLabel](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzformlabel.md) |
| 0.40 | 1 | [SlotMachine](naive-ui-slotmachine.md) |
| 0.40 | 1 | [Drawer](../ant-design-ant-design/antd-drawer.md) |
| 0.40 | 1 | [NzBadge](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzbadge.md) |
| 0.40 | 1 | [NzSiderTrigger](../ng-zorro-ng-zorro-antd/ng-zorro-antd-nzsidertrigger.md) |
| 0.40 | 1 | [Spin](naive-ui-spin.md) |
| 0.40 | 2 | [Scrollbar](naive-ui-scrollbar.md), [XScrollbar](naive-ui-xscrollbar.md) |
| 0.40 | 1 | [Image](naive-ui-image.md) |

> [!NOTE]
>
> Components at the same distance are grouped, because there is no order between them. The largest group here has 2. Rhodist measures them as identical, which is expected for thin wrappers that only pass another component through.

## Where these numbers came from

- Source: `src/menu/src/MenuOptionContent.tsx`
- Read on 2026-12-02
- Fingerprint `bc26df0ec8b1`
- Scored against contract `0.1.0`
- **Rhodist never ran this component.** Every number comes from reading its source code.
