---
name: Navigation
repository: rhodist-pilot/ng-zorro-antd
source: scripts/site/doc/app/header/navigation.component.ts
framework: Angular
written or installed: written
owner: none
score: 72.61
findings:
  - component description
  - composed content
  - edge case coverage
  - import hygiene
  - state coverage
  - test existence
  - translatable text
  - usage examples
  - usage guidance
very similar components: none
component version: 0.0.0-NOT-USED
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Navigation

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Navigation
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Testing"], a5["Performance"], a6["Code Quality"], a7["Dependencies"], a8["Internationalization"], a9["Composition & Integration"], a10["Security"]
  curve c["Navigation"]{1.0000, 1.0000, 1.0000, 0.1000, 0.0000, 1.0000, 0.9167, 1.0000, 0.4286, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Resilience & Error Handling, Versioning & Stability.

### Findings

#### Testing

- **Edge-case tests.** Add tests for the uncovered edge cases and name them clearly so they are discoverable. Missing: empty, null, disabled, overflow, boundary. _Effort: medium._
- **Tests exist.** Create a test file for this component. Untested components cannot be confidently maintained or refactored. _Effort: medium._

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Documented states.** Add examples for each state this component has. Missing: default. _Effort: small._
- **Usage examples.** Add usage examples showing common configurations. None were found. _Effort: small._
- **Usage guidance.** Add a section to this component's package README saying when to use — and when not to use — the components it ships, so consumers can pick the right one. This is one file per package, shared by every component in it. _Effort: small._

#### Internationalization

- **Translatable text.** Wrap the 2 hardcoded strings in the org's i18n function, or accept them through an input. Hardcoded strings lock the component to one language. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Code Quality

- **Import hygiene.** Replace the 3 deep imports with imports from package entry points, which survive internal restructuring. _Effort: small._

#### Performance

- **Dependency weight.** The component delivers 4.9 KB of code from outside its repository, most of it from @angular/cdk. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

## Similarity

```mermaid
quadrantChart
    title Navigation
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Navigation: [0.93, 0.50] radius: 8, color: #1a7f37
    ContributorsList: [0.51, 0.36]
    NzFloatButton: [0.44, 0.44]
    NzFloatButtonTop: [0.44, 0.31]
    ComponentMeta: [0.42, 0.19]
    Side: [0.41, 0.39]
    SidebarNavMainItems: [0.40, 0.36]
    SidebarNavItems: [0.40, 0.36]
    FooterItem: [0.40, 0.43]
```

Nothing is very similar to this component; these are the closest. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [ContributorsList](ng-zorro-antd-contributorslist.md) | ng-zorro-antd | Angular | 64.0 | Both are lists. Both have a link that can open somewhere else and go somewhere, and have a list. | Only this one can be pressed, has a list that can show content, and has text that can show content. Only ContributorsList has a link in a list. |
| [NzFloatButton](ng-zorro-antd-nzfloatbutton.md) | ng-zorro-antd | Angular | 68.9 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list in a list item, a link in a list item and a list item in a list. Only NzFloatButton can carry a label, and has a link and a button. Not found in NzFloatButton: what it is for. |
| [NzFloatButtonTop](ng-zorro-antd-nzfloatbuttontop.md) | ng-zorro-antd | Angular | 61.3 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list in a list item, a link in a list item and a list item in a list. Only NzFloatButtonTop can carry a label, and has a link and a button. Not found in NzFloatButtonTop: what it is for. |
| [ComponentMeta](ng-zorro-antd-componentmeta.md) | ng-zorro-antd | Angular | 53.8 | Both can be pressed, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one has a list that can show content, and has a list in a list item and a link in a list item. Only ComponentMeta has a link and a button. Not found in ComponentMeta: what it is for. |
| [Side](ng-zorro-antd-side.md) | ng-zorro-antd | Angular | 65.9 | Both are lists. Both can go somewhere, have text that can show content, and have a list in a list item and a list item in a list. | Only this one can be pressed, and has a link that can open somewhere else. |
| [SidebarNavMainItems](../rhodist-pilot-bits-ui/docs-sidebarnavmainitems.md) | docs | Svelte | 64.1 | Both can appear only sometimes, have a link that can open somewhere else and go somewhere, and have text that can show content. | This one is a list and SidebarNavMainItems is a link. Only this one can be pressed, has a list that can show content, and has a list in a list item. |
| [SidebarNavItems](../rhodist-pilot-bits-ui/docs-sidebarnavitems.md) | docs | Svelte | 64.1 | Both can appear only sometimes, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one can be pressed, has a list that can show content, and has a list in a list item. Only SidebarNavItems has a link and text. Not found in SidebarNavItems: what it is for. |
| [FooterItem](ng-zorro-antd-footeritem.md) | ng-zorro-antd | Angular | 68.2 | Both can appear only sometimes, have a link that can open somewhere else and go somewhere, and have text that can show content. | Only this one can be pressed, has a list that can show content, and has a list in a list item. Only FooterItem has a link, text and room for content. Not found in FooterItem: what it is for. |
