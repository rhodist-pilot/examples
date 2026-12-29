---
name: NzSplitter
repository: rhodist-pilot/ng-zorro-antd
source: components/splitter/splitter.component.ts
framework: Angular
written or installed: written
owner: "@laffery"
score: 71.28
findings:
  - accessibility tests
  - changelog
  - component description
  - composed content
  - edge case coverage
  - empty state handling
  - error containment
  - few runtime dependencies
  - import hygiene
  - input documentation
  - loading state handling
  - pluralization
  - simple functions
  - small files
  - ssr compatibility
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzSplitter

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzSplitter
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Resilience & Error Handling"], a10["Composition & Integration"], a11["Versioning & Stability"], a12["Security"]
  curve c["NzSplitter"]{1.0000, 1.0000, 1.0000, 0.0571, 0.5385, 0.5952, 0.7992, 1.0000, 0.0000, 0.4000, 0.3750, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

### Findings

#### Internationalization

- **Plurals.** Text about amounts may read wrong in languages that form plurals differently. Use a pluralization function instead of building the text by hand. _Effort: medium._

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._
- **Input documentation.** Undocumented inputs: nzLazy, onNzResizeStart, onNzResize, onNzResizeEnd. Say what each one controls, which values it accepts and its default. _Effort: small._

#### Composition & Integration

- **Custom content.** Teams can't put their own content inside the component. Accept content as an input. _Effort: large._
- **Server rendering.** The component can crash when a page is built on a server. Check that browser-only features are available before using them. _Effort: medium._

#### Resilience & Error Handling

- **Empty state.** The component shows nothing helpful when it has no data. Show a message or a next step instead. _Effort: medium._
- **Error containment.** If something fails inside this component, it could break what's around it too. Catch the error and show a fallback. _Effort: medium._
- **Loading state.** The component doesn't show that content is loading. Show a loading state while people wait. _Effort: medium._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 82.5 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 13.2 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 8.7 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 8 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 17 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **File size.** The component is 408 lines long, which makes it hard to read and change. Split it into smaller pieces. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title NzSplitter
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzSplitter: [0.93, 0.50] radius: 8, color: #1a7f37
    Affix: [0.52, 0.63]
    Anchor: [0.52, 0.53]
    CalendarHeading: [0.52, 0.40]
    CommandGroup: [0.52, 0.49]
    CommandSeparator: [0.52, 0.47]
    DateRangeFieldDemo: [0.52, 0.31]
    DateRangePickerDemo: [0.52, 0.30]
    Folder: [0.52, 0.38]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Affix](../rhodist-pilot-ant-design/antd-affix.md) | antd | React | 79.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Affix: what it is for. |
| [Anchor](../rhodist-pilot-ant-design/antd-anchor.md) | antd | React | 73.0 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in Anchor: what it is for. |
| [CalendarHeading](../rhodist-pilot-bits-ui/bits-ui-calendarheading.md) | bits-ui | Svelte | 65.3 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CalendarHeading: what it is for. |
| [CommandGroup](../rhodist-pilot-bits-ui/bits-ui-commandgroup.md) | bits-ui | Svelte | 70.9 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandGroup: what it is for. |
| [CommandSeparator](../rhodist-pilot-bits-ui/bits-ui-commandseparator.md) | bits-ui | Svelte | 69.8 | Both can be hidden, appear only sometimes and show content. | Not found in this one: what it is for and what it is made of. Not found in CommandSeparator: what it is for. |
| [DateRangeFieldDemo](../rhodist-pilot-bits-ui/docs-daterangefielddemo.md) | docs | Svelte | 59.7 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [DateRangePickerDemo](../rhodist-pilot-bits-ui/docs-daterangepickerdemo.md) | docs | Svelte | 59.0 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
| [Folder](../ant-design-x/ant-design-x-folder.md) | @ant-design/x | React | 64.3 | Both can be hidden, appear only sometimes and show content. | Not found in either: what it is for and what it is made of. |
