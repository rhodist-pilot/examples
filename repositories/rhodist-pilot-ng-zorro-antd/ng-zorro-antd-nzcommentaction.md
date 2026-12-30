---
name: NzCommentAction
repository: rhodist-pilot/ng-zorro-antd
source: components/comment/comment-cells.ts
framework: Angular
written or installed: written
owner: "@hsuanxyz"
score: 74.5
findings:
  - accessibility tests
  - changelog
  - component description
  - edge case coverage
  - few runtime dependencies
  - import hygiene
  - state coverage
  - tree shakability
  - usage examples
  - usage guidance
  - visual regression baseline
very similar components: none
component version: 22.2.1
contract version: 0.1.0
rhodist version: source-253f0ffe9790
---

# NzCommentAction

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title NzCommentAction
  axis a0["Design Token Compliance"], a1["API Design"], a2["Documentation"], a3["Testing"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Composition & Integration"], a8["Versioning & Stability"], a9["Security"]
  curve c["NzCommentAction"]{1.0000, 1.0000, 0.0000, 0.4000, 0.5952, 0.9167, 1.0000, 1.0000, 1.0000, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Accessibility, Internationalization, Resilience & Error Handling.

### Findings

#### Documentation

- **Changelog.** The component's package has no changelog, so teams can't see what an update changes. Add one CHANGELOG file to the package, listing what changed in each version. _Effort: small._
- **Component description.** The component has no description. Describe what it does and when to use it. _Effort: small._
- **Documented states.** States the documentation doesn't show: default. Add an example of each one. _Effort: small._
- **Usage examples.** The documentation has no usage examples. Add examples of common uses. _Effort: small._
- **Usage guidance.** The component's package doesn't say when to use its components, or when not to. Add a section on this to the package's README. _Effort: small._

#### Testing

- **Accessibility tests.** The tests don't check accessibility. Add automated accessibility checks, and find elements by their role and name. _Effort: medium._
- **Edge-case tests.** Edge cases the tests don't cover: empty, null, disabled, overflow, boundary. Add a test for each one, with the edge case in its name. _Effort: medium._
- **Visual tests.** No test catches a change to how the component looks. Add visual tests that compare it with a saved image. _Effort: medium._

#### Performance

- **Partial downloads.** Teams may download parts of this package they don't use: unused code can't be dropped, importing it may run code. Publish the package so a build can leave out what isn't used. _Effort: medium._
- **Runtime dependencies.** The component needs 4 other packages to run, and each one adds size, risk and upkeep. Remove the ones it can do without. _Effort: large._
- **Dependency weight.** The component brings in 13.5 KB of code from outside its repository, mostly from @angular/cdk. Import only what's needed, choose smaller packages, or write small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Import structure.** The code has 1 import from inside another package, which can break when it updates. Import only from a package's public entry points. _Effort: small._

## Similarity

```mermaid
quadrantChart
    title NzCommentAction
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    NzCommentAction: [0.93, 0.50] radius: 8, color: #1a7f37
    FloatingPortalLite: [0.55, 0.45]
    HoistFormFields: [0.55, 0.33]
    LoadingBarProvider: [0.55, 0.31]
    ExposedDropdownMenuBox: [0.55, 0.72]
    NavigationMenuContent: [0.55, 0.71]
    Notifications: [0.55, 0.50]
    Scrim: [0.55, 0.34]
    Announce: [0.54, 0.56]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [FloatingPortalLite](../mui-base-ui/base-ui-react-floatingportallite.md) | @base-ui/react | React | 71.7 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [HoistFormFields](../rhodist-pilot-headlessui/headlessui-react-hoistformfields.md) | @headlessui/react | React | 64.1 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [LoadingBarProvider](../rhodist-pilot-naive-ui/naive-ui-loadingbarprovider.md) | naive-ui | Vue | 62.8 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Not found in either: what it is for. |
| [ExposedDropdownMenuBox](../compose-material3/material3-exposeddropdownmenubox.md) | material3 | Jetpack Compose | 87.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in ExposedDropdownMenuBox: what it is for and what it is made of. |
| [NavigationMenuContent](../mui-base-ui/base-ui-react-navigationmenucontent.md) | @base-ui/react | React | 86.9 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in NavigationMenuContent: what it is for and what it is made of. |
| [Notifications](../react-component-notification/rc-component-notification-notifications.md) | @rc-component/notification | React | 74.4 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in Notifications: what it is for and what it is made of. |
| [Scrim](../compose-material3/material3-commonmain-androidx-compose-material3-modalbottomsheet-scrim.md) | material3 | Jetpack Compose | 64.8 | Both can appear elsewhere on the page and appear only sometimes. | Not found in this one: what it is for. Not found in Scrim: what it is for and what it is made of. |
| [Announce](../rhodist-pilot-primitives/radix-ui-react-announce-announce.md) | @radix-ui/react-announce | React | 78.2 | Both can appear elsewhere on the page and appear only sometimes, and have room for content. | Only Announce can show content. Not found in either: what it is for. |
