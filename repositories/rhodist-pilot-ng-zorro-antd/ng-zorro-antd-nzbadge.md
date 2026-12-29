---
name: NzBadge
repository: rhodist-pilot/ng-zorro-antd
source: components/badge/badge.component.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 72.81
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few inputs
  - few runtime dependencies
  - import hygiene
  - input defaults
  - input documentation
  - null tolerance
  - simple functions
  - state coverage
  - tree shakability
  - typed inputs
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-104857db1256
---

# NzBadge

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzBadge
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Internationalization"], a8["Resilience & Error Handling"], a9["Composition & Integration"], a10["Versioning & Stability"], a11["Security"]
  curve c["NzBadge"]{1.0000, 0.7400, 0.0000, 0.4800, 0.5952, 0.8917, 1.0000, 1.0000, 0.6154, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Input documentation.** Undocumented inputs: nzShowZero, nzShowDot, nzStandalone, nzDot, nzOverflowCount, nzColor, nzStyle, nzText, nzTitle, nzStatus, nzCount, nzOffset, nzSize. Say what each one controls, which values it accepts and its default. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, disabled, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Bundle size.** The component's code is 43.0 KB, over the organization's size budget. Remove unused code, or replace heavy dependencies with lighter ones. This does not affect the score. _Effort: medium._
- **Compressed bundle size.** The component's compressed code is 7.5 KB, over the organization's size budget. Remove code and dependencies it doesn't need. This does not affect the score. _Effort: medium._
- **Dependency weight.** The component brings in 4.9 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Resilience & Error Handling

- **Optional inputs left out.** The component uses 5 optional inputs without checking for a value, so it could break when one is left out. Give each one a default, or check for it before using it. _Effort: medium._

#### API Design

- **Input defaults.** Some optional inputs have no default, so it's unclear what happens when they're left out. Give each one a sensible default. _Effort: medium._
- **Typed inputs.** Inputs that don't say what kind of value they accept: nzShowZero, nzShowDot, nzStandalone, nzDot. Add a type to each one. _Effort: medium._
- **Input count.** The component takes 13 inputs, which makes it hard to learn. Split it into smaller components, or group related inputs together. _Effort: large._

#### Code Quality

- **Import structure.** The code has 5 imports from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._
- **Complexity.** One function has 12 paths through it, which makes it hard to change safely. Split it into smaller, named functions. _Effort: medium._
- **Coding rules.** The code breaks the organization's coding rules, with 1 error. Fix each one. This does not affect the score. _Effort: medium._
  - `badge.component.ts:96`: Empty fallbacks in spreads are unnecessary

### Impact

```mermaid
flowchart LR
  p0["nz-badge-sup"] --> c["NzBadge"]
  c --> u0["NzFloatButtonContent"]
```

**Components built on NzBadge**

- [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md)

## Similarity

```mermaid
quadrantChart
    title NzBadge
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzBadge: [0.93, 0.50] radius: 8, color: #1a7f37
    PriceTag: [0.44, 0.49]
    ScrollNumber: [0.44, 0.54]
    Badge: [0.42, 0.61]
    NzFloatButtonContent: [0.36, 0.56]
    LogLoader: [0.36, 0.31]
    Callout: [0.36, 0.76]
    NzBadgeSup: [0.35, 0.46]
    NzTreeNodeTitle: [0.35, 0.53]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [PriceTag](../rhodist-pilot-known-components/fixture-installed-storefront-pricetag.md) | @fixture/installed-storefront | React | 72.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |
| [ScrollNumber](../rhodist-pilot-ant-design/antd-scrollnumber.md) | antd | React | 75.1 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Not found in this one: what it is for. |
| [Badge](../rhodist-pilot-ant-design/antd-badge.md) | antd | React | 79.1 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Only Badge has room for content in text. Not found in this one: what it is for. |
| [NzFloatButtonContent](ng-zorro-antd-nzfloatbuttoncontent.md) | ng-zorro-antd | Angular | 76.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [LogLoader](../rhodist-pilot-naive-ui/naive-ui-logloader.md) | naive-ui | Vue | 61.3 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has room for content. Only LogLoader has an icon that can draw a picture, and has an icon in an image and room for content in an image. Not found in either: what it is for. |
| [Callout](../rhodist-pilot-known-components/fixture-feature-vue-scss-callout.md) | @fixture/feature-vue-scss | Vue | 88.6 | Both can carry a label and appear only sometimes, and have text that can show content. | Only this one has text and room for content. Only Callout has a button in a note and room for content in a note. Not found in this one: what it is for. |
| [NzBadgeSup](ng-zorro-antd-nzbadgesup.md) | ng-zorro-antd | Angular | 70.7 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
| [NzTreeNodeTitle](ng-zorro-antd-nztreenodetitle.md) | ng-zorro-antd | Angular | 74.4 | Both can carry a label and appear only sometimes, and have text that can show content. | Not found in either: what it is for. |
