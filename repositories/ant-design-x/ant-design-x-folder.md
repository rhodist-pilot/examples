---
name: Folder
repository: ant-design/x
source: es/folder/index.js
framework: React
written or installed: installed
owner: none
score: 64.27
findings:
  - component description
  - composed content
  - empty state handling
  - few inputs
  - few runtime dependencies
  - input defaults
  - input documentation
  - loading state handling
  - null tolerance
  - pluralization
  - simple functions
very similar components: none
component version: 2.10.0
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# Folder

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Folder
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Performance"], a4["Code Quality"], a5["Dependencies"], a6["Internationalization"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Folder"]{1.0000, 0.7368, 0.0457, 0.5000, 0.7500, 1.0000, 0.0000, 0.3833, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Versioning & Stability. Could not be checked: Accessibility, Testing.

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Documentation

- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: prefixCls, className, classNames, styles, style, directoryIcons, treeData, selectable, selectedFile, defaultSelectedFile, onSelectedFileChange, directoryTreeWith, emptyRender, previewRender, defaultExpandedPaths, expandedPaths, defaultExpandAll, onExpandedPathsChange, fileContentService, onFileClick, onFolderClick, directoryTitle, previewTitle. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._
- **Optional inputs left out.** The component uses 13 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component needs 13 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 324.6 KB of code from outside its repository, mostly from @ant-design/cssinjs, react-syntax-highlighter, @rc-component/util. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._
- **Bundle size.** The component's code is 51.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._

#### API Design

- **Input count.** The component takes 25 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._
- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._

#### Code Quality

- **Complexity.** One function has 58 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 2 errors. Fix each one. This does not affect the score. _Effort: medium._
  - `index.js:149`: React Hook useEffect has a missing dependency: 'isValidSelectedFile'
  - `index.js:258`: React Hook useEffect has missing dependencies: 'locale.noService', and 'locale.loadError'
- **Framework practices.** The code breaks some of its framework's recommended practices. Follow the framework's recommendations. This does not affect the score. _Effort: medium._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._

### Impact

```mermaid
flowchart LR
  p0["DirectoryTree"] --> c["Folder"]
  p1["FilePreview"] --> c
  p2["Flex"] --> c
  p3["Splitter"] --> c
  p4["Splitter.Panel"] --> c
```

## Similarity

```mermaid
quadrantChart
    title Folder
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Folder: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.52, 0.75]
    Anchor: [0.52, 0.67]
    CalendarHeading: [0.52, 0.56]
    CommandGroup: [0.52, 0.61]
    CommandSeparator: [0.52, 0.59]
    DateRangeFieldDemo: [0.52, 0.42]
    DateRangePickerDemo: [0.52, 0.41]
    NodeList: [0.52, 0.60]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Affix](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
| [Anchor](../rhodist-pilot-ant-design/antd-anchor.md) | antd | React | 74.2 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Anchor: what it is for. |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 68.1 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CalendarHeading: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandGroup: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandSeparator: what it is for. |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [NodeList](../react-component-tree/rc-component-tree-nodelist.md) | @rc-component/tree | React | 70.2 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. |

## What could not be checked

- **Labels from the page.** Not checked, because Rhodist could not tell which element receives an attribute set on this component, such as a label. This does not affect the score.
- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual tests.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
