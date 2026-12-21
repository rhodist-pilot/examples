---
name: TableHeader
repository: rhodist-pilot/bits-ui
source: docs/src/lib/components/ui/table/table-header.svelte
framework: Svelte
written or installed: written
owner: none
score: 55.42
findings:
  - changelog
  - component description
  - edge case coverage
  - element access
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - state coverage
  - test existence
  - typed inputs
  - usage examples
  - usage guidance
very similar components:
  - TableBody
  - TableFooter
  - Tbody
  - Thead
component version: 0.0.0
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# TableHeader

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title TableHeader
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["TableHeader"]{1.0000, 0.2000, 0.0000, 0.0000, 1.0000, 0.9167, 1.0000, 0.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Versioning & Stability.

### Findings

#### Documentation

- **Changelog.** Add a CHANGELOG to this component's package, documenting what changed in each version, so consumers know what to expect when they update. This is one file per package, shared by every component in it. _Effort: small._
- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: class, children. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Resilience & Error Handling

- **Missing optional inputs.** Add defensive access for the 2 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### API Design

- **Element access.** Forward refs to the root element so consumers can measure it, focus it, or animate it. _Effort: medium._
- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._
- **Typed inputs.** Add types to every public input. Untyped: class, children. _Effort: medium._

#### Code Quality

- **Import hygiene.** Replace the 2 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Bundle size.** The raw bundle is 101065 bytes. Remove unused code, replace heavy dependencies, or extract shared utilities. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component delivers 106.5 KB of code from outside its repository, most of it from tailwind-merge, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The gzipped bundle is 8969 bytes. Remove code the component does not need. Compression already shrinks repetition, so what is left to cut is unique code and dependencies. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title TableHeader
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    TableHeader: [0.93, 0.50] radius: 8, color: #1a7f37
    TableBody: [0.78, 0.50]
    TableFooter: [0.78, 0.50]
    Tbody: [0.78, 0.78]
    Thead: [0.78, 0.78]
    NzTfootSummary: [0.72, 0.84]
    CalendarGridBody: [0.71, 0.58]
    CalendarGridHead: [0.71, 0.58]
    CdkTable: [0.51, 0.97]
```

The most similar is TableBody. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [TableBody](docs-tablebody.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [TableFooter](docs-tablefooter.md) | docs | Svelte | 55.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [Tbody](../rhodist-pilot-naive-ui/naive-ui-tbody.md) | naive-ui | Vue | 72.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [Thead](../rhodist-pilot-naive-ui/naive-ui-thead.md) | naive-ui | Vue | 72.4 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | — |
| [NzTfootSummary](../rhodist-pilot-ng-zorro-antd/ng-zorro-antd-nztfootsummary.md) | ng-zorro-antd | Angular | 76.0 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only NzTfootSummary can appear only sometimes. |
| [CalendarGridBody](bits-ui-calendargridbody.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only CalendarGridBody can appear only sometimes, and has room for content. |
| [CalendarGridHead](bits-ui-calendargridhead.md) | bits-ui | Svelte | 60.2 | Both are row groups. Both have a row group that can show content, and have room for content in a row group. | Only CalendarGridHead can appear only sometimes, and has room for content. |
| [CdkTable](../angular-components/angular-cdk-cdktable.md) | @angular/cdk | Angular | 87.1 | Both have a row group that can show content. | Only this one has room for content in a row group. Only CdkTable can appear only sometimes, and has room for content. Not found in CdkTable: what it is for. |
