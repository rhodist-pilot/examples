---
name: Icon
repository: ant-design/ant-design-icons
source: es/components/AntdIcon.js
framework: React
written or installed: installed
owner: none
score: 73.43
findings:
  - component description
  - composed content
  - few runtime dependencies
  - input defaults
  - input documentation
  - keyboard operability
  - null tolerance
  - required input defaults
  - semantic elements
  - simple functions
very similar components:
  - AccountBookFilled
  - AccountBookOutlined
  - AccountBookTwoTone
  - AimOutlined
  - AlertFilled
  - AlertOutlined
  - AlertTwoTone
  - Icon · @ant-design/icons
component version: 6.3.4
contract version: 0.1.0
rhodist version: source-42e1f44fabbe
---

# Icon

[← all components](../../README.md)

## Quality

### Scores by dimension

```mermaid
radar-beta
  title Icon
  axis a0["Accessibility"], a1["Design Token Compliance"], a2["API Design"], a3["Documentation"], a4["Performance"], a5["Code Quality"], a6["Dependencies"], a7["Resilience & Error Handling"], a8["Composition & Integration"], a9["Security"]
  curve c["Icon"]{0.7600, 1.0000, 0.8333, 0.0000, 0.9286, 0.9750, 1.0000, 0.1111, 0.7500, 1.0000}
  max 1
  min 0
  showLegend false
```

Does not apply to this component: Internationalization, Versioning & Stability. Could not be checked: Testing.

### Findings

#### Documentation

- **Component description.** Add a description explaining what this component does, when to use it, and how it fits in the system. _Effort: small._
- **Input documentation.** Document each input with what it controls, which values are valid, and what happens by default. Undocumented: getTwoToneColor, setTwoToneColor, icon, twoToneColor, spin, rotate, className, tabIndex, onClick. _Effort: small._

#### Resilience & Error Handling

- **Missing required inputs.** Add fallback behavior for the untyped required inputs 'getTwoToneColor', 'setTwoToneColor', or declare a type so the compiler enforces them. A missing required input should degrade visibly rather than throw. _Effort: medium._
- **Missing optional inputs.** Add defensive access for the 5 optional inputs consumed without a guard — a null check, a default, or safe navigation. _Effort: medium._

#### Composition & Integration

- **Composed content.** Accept composed content so consumers can customize the component's interior without forking it. _Effort: large._

#### Accessibility

- **Keyboard operability.** Add keyboard event handling to every interactive element. Activation elements need Enter and Space; menus need Arrow keys; dismissible overlays need Escape. _Effort: medium._
- **Semantic elements.** Use the element the platform provides for this purpose instead of a generic container annotated to behave like one, so its meaning does not depend on an annotation staying correct. _Effort: medium._

#### API Design

- **Input defaults.** Provide sensible defaults for optional inputs so consumers configure only what they need to change. _Effort: medium._

#### Performance

- **Runtime dependencies.** The component declares 4 runtime dependencies. Remove the ones it does not need, or replace small ones with the component's own code. _Effort: large._
- **Dependency weight.** The component delivers 26.2 KB of code from outside its repository, most of it from @ant-design/fast-color, @ant-design/colors, clsx. Import only the parts it uses, prefer smaller packages, or write the small parts yourself. This does not affect the score. _Effort: medium._

#### Code Quality

- **Complexity.** The most complex function has a cyclomatic complexity of 12. Extract conditions into named helpers, or decompose the function. _Effort: medium._
- **Lint violations.** Fix these 2 errors. This does not affect the score. _Effort: medium._
  - `AntdIcon.js:3`: '\_extends' is a function.
  - `Icon.js:1`: '\_extends' is a function.

### Impact

```mermaid
flowchart LR
  p0["ReactIcon"] --> c["Icon"]
  c --> u0["AccountBookTwoTone"]
  c --> u1["AlertTwoTone"]
  c --> u2["ApiTwoTone"]
  c --> u3["AppstoreTwoTone"]
  c --> u4["AudioTwoTone"]
  c --> u5["BankTwoTone"]
  c --> u6["BellTwoTone"]
  c --> u7["BookTwoTone"]
  c --> u8["BoxPlotTwoTone"]
  c --> u9["BugTwoTone"]
  c --> u10["140 more"]
```

**Components built on Icon**

- [AccountBookTwoTone](ant-design-icons-accountbooktwotone.md)
- [AlertTwoTone](ant-design-icons-alerttwotone.md)
- [ApiTwoTone](ant-design-icons-apitwotone.md)
- [AppstoreTwoTone](ant-design-icons-appstoretwotone.md)
- [AudioTwoTone](ant-design-icons-audiotwotone.md)
- [BankTwoTone](ant-design-icons-banktwotone.md)
- [BellTwoTone](ant-design-icons-belltwotone.md)
- [BookTwoTone](ant-design-icons-booktwotone.md)
- [BoxPlotTwoTone](ant-design-icons-boxplottwotone.md)
- [BugTwoTone](ant-design-icons-bugtwotone.md)

<details>
<summary>140 more</summary>

- [BuildTwoTone](ant-design-icons-buildtwotone.md)
- [BulbTwoTone](ant-design-icons-bulbtwotone.md)
- [CalculatorTwoTone](ant-design-icons-calculatortwotone.md)
- [CalendarTwoTone](ant-design-icons-calendartwotone.md)
- [CameraTwoTone](ant-design-icons-cameratwotone.md)
- [CarryOutTwoTone](ant-design-icons-carryouttwotone.md)
- [CarTwoTone](ant-design-icons-cartwotone.md)
- [CheckCircleTwoTone](ant-design-icons-checkcircletwotone.md)
- [CheckSquareTwoTone](ant-design-icons-checksquaretwotone.md)
- [CiCircleTwoTone](ant-design-icons-cicircletwotone.md)
- [CiTwoTone](ant-design-icons-citwotone.md)
- [ClockCircleTwoTone](ant-design-icons-clockcircletwotone.md)
- [CloseCircleTwoTone](ant-design-icons-closecircletwotone.md)
- [CloseSquareTwoTone](ant-design-icons-closesquaretwotone.md)
- [CloudTwoTone](ant-design-icons-cloudtwotone.md)
- [CodeTwoTone](ant-design-icons-codetwotone.md)
- [CompassTwoTone](ant-design-icons-compasstwotone.md)
- [ContactsTwoTone](ant-design-icons-contactstwotone.md)
- [ContainerTwoTone](ant-design-icons-containertwotone.md)
- [ControlTwoTone](ant-design-icons-controltwotone.md)
- [CopyrightCircleTwoTone](ant-design-icons-copyrightcircletwotone.md)
- [CopyrightTwoTone](ant-design-icons-copyrighttwotone.md)
- [CopyTwoTone](ant-design-icons-copytwotone.md)
- [CreditCardTwoTone](ant-design-icons-creditcardtwotone.md)
- [CrownTwoTone](ant-design-icons-crowntwotone.md)
- [CustomerServiceTwoTone](ant-design-icons-customerservicetwotone.md)
- [DashboardTwoTone](ant-design-icons-dashboardtwotone.md)
- [DatabaseTwoTone](ant-design-icons-databasetwotone.md)
- [DeleteTwoTone](ant-design-icons-deletetwotone.md)
- [DiffTwoTone](ant-design-icons-difftwotone.md)
- [DislikeTwoTone](ant-design-icons-disliketwotone.md)
- [DollarCircleTwoTone](ant-design-icons-dollarcircletwotone.md)
- [DollarTwoTone](ant-design-icons-dollartwotone.md)
- [DownCircleTwoTone](ant-design-icons-downcircletwotone.md)
- [DownSquareTwoTone](ant-design-icons-downsquaretwotone.md)
- [EditTwoTone](ant-design-icons-edittwotone.md)
- [EnvironmentTwoTone](ant-design-icons-environmenttwotone.md)
- [EuroCircleTwoTone](ant-design-icons-eurocircletwotone.md)
- [EuroTwoTone](ant-design-icons-eurotwotone.md)
- [ExclamationCircleTwoTone](ant-design-icons-exclamationcircletwotone.md)
- [ExperimentTwoTone](ant-design-icons-experimenttwotone.md)
- [EyeInvisibleTwoTone](ant-design-icons-eyeinvisibletwotone.md)
- [EyeTwoTone](ant-design-icons-eyetwotone.md)
- [FileAddTwoTone](ant-design-icons-fileaddtwotone.md)
- [FileExcelTwoTone](ant-design-icons-fileexceltwotone.md)
- [FileExclamationTwoTone](ant-design-icons-fileexclamationtwotone.md)
- [FileImageTwoTone](ant-design-icons-fileimagetwotone.md)
- [FileMarkdownTwoTone](ant-design-icons-filemarkdowntwotone.md)
- [FilePdfTwoTone](ant-design-icons-filepdftwotone.md)
- [FilePptTwoTone](ant-design-icons-fileppttwotone.md)
- [FileTextTwoTone](ant-design-icons-filetexttwotone.md)
- [FileTwoTone](ant-design-icons-filetwotone.md)
- [FileUnknownTwoTone](ant-design-icons-fileunknowntwotone.md)
- [FileWordTwoTone](ant-design-icons-filewordtwotone.md)
- [FileZipTwoTone](ant-design-icons-fileziptwotone.md)
- [FilterTwoTone](ant-design-icons-filtertwotone.md)
- [FireTwoTone](ant-design-icons-firetwotone.md)
- [FlagTwoTone](ant-design-icons-flagtwotone.md)
- [FolderAddTwoTone](ant-design-icons-folderaddtwotone.md)
- [FolderOpenTwoTone](ant-design-icons-folderopentwotone.md)
- [FolderTwoTone](ant-design-icons-foldertwotone.md)
- [FrownTwoTone](ant-design-icons-frowntwotone.md)
- [FundTwoTone](ant-design-icons-fundtwotone.md)
- [FunnelPlotTwoTone](ant-design-icons-funnelplottwotone.md)
- [GiftTwoTone](ant-design-icons-gifttwotone.md)
- [GoldTwoTone](ant-design-icons-goldtwotone.md)
- [HddTwoTone](ant-design-icons-hddtwotone.md)
- [HeartTwoTone](ant-design-icons-hearttwotone.md)
- [HighlightTwoTone](ant-design-icons-highlighttwotone.md)
- [HomeTwoTone](ant-design-icons-hometwotone.md)
- [HourglassTwoTone](ant-design-icons-hourglasstwotone.md)
- [Html5TwoTone](ant-design-icons-html5twotone.md)
- [IdcardTwoTone](ant-design-icons-idcardtwotone.md)
- [InfoCircleTwoTone](ant-design-icons-infocircletwotone.md)
- [InsuranceTwoTone](ant-design-icons-insurancetwotone.md)
- [InteractionTwoTone](ant-design-icons-interactiontwotone.md)
- [LayoutTwoTone](ant-design-icons-layouttwotone.md)
- [LeftCircleTwoTone](ant-design-icons-leftcircletwotone.md)
- [LeftSquareTwoTone](ant-design-icons-leftsquaretwotone.md)
- [LikeTwoTone](ant-design-icons-liketwotone.md)
- [LockTwoTone](ant-design-icons-locktwotone.md)
- [MailTwoTone](ant-design-icons-mailtwotone.md)
- [MedicineBoxTwoTone](ant-design-icons-medicineboxtwotone.md)
- [MehTwoTone](ant-design-icons-mehtwotone.md)
- [MessageTwoTone](ant-design-icons-messagetwotone.md)
- [MinusCircleTwoTone](ant-design-icons-minuscircletwotone.md)
- [MinusSquareTwoTone](ant-design-icons-minussquaretwotone.md)
- [MobileTwoTone](ant-design-icons-mobiletwotone.md)
- [MoneyCollectTwoTone](ant-design-icons-moneycollecttwotone.md)
- [NotificationTwoTone](ant-design-icons-notificationtwotone.md)
- [PauseCircleTwoTone](ant-design-icons-pausecircletwotone.md)
- [PhoneTwoTone](ant-design-icons-phonetwotone.md)
- [PictureTwoTone](ant-design-icons-picturetwotone.md)
- [PieChartTwoTone](ant-design-icons-piecharttwotone.md)
- [PlayCircleTwoTone](ant-design-icons-playcircletwotone.md)
- [PlaySquareTwoTone](ant-design-icons-playsquaretwotone.md)
- [PlusCircleTwoTone](ant-design-icons-pluscircletwotone.md)
- [PlusSquareTwoTone](ant-design-icons-plussquaretwotone.md)
- [PoundCircleTwoTone](ant-design-icons-poundcircletwotone.md)
- [PrinterTwoTone](ant-design-icons-printertwotone.md)
- [ProfileTwoTone](ant-design-icons-profiletwotone.md)
- [ProjectTwoTone](ant-design-icons-projecttwotone.md)
- [PropertySafetyTwoTone](ant-design-icons-propertysafetytwotone.md)
- [PushpinTwoTone](ant-design-icons-pushpintwotone.md)
- [QuestionCircleTwoTone](ant-design-icons-questioncircletwotone.md)
- [ReconciliationTwoTone](ant-design-icons-reconciliationtwotone.md)
- [RedEnvelopeTwoTone](ant-design-icons-redenvelopetwotone.md)
- [RestTwoTone](ant-design-icons-resttwotone.md)
- [RightCircleTwoTone](ant-design-icons-rightcircletwotone.md)
- [RightSquareTwoTone](ant-design-icons-rightsquaretwotone.md)
- [RocketTwoTone](ant-design-icons-rockettwotone.md)
- [SafetyCertificateTwoTone](ant-design-icons-safetycertificatetwotone.md)
- [SaveTwoTone](ant-design-icons-savetwotone.md)
- [ScheduleTwoTone](ant-design-icons-scheduletwotone.md)
- [SecurityScanTwoTone](ant-design-icons-securityscantwotone.md)
- [SettingTwoTone](ant-design-icons-settingtwotone.md)
- [ShoppingTwoTone](ant-design-icons-shoppingtwotone.md)
- [ShopTwoTone](ant-design-icons-shoptwotone.md)
- [SkinTwoTone](ant-design-icons-skintwotone.md)
- [SlidersTwoTone](ant-design-icons-sliderstwotone.md)
- [SmileTwoTone](ant-design-icons-smiletwotone.md)
- [SnippetsTwoTone](ant-design-icons-snippetstwotone.md)
- [SoundTwoTone](ant-design-icons-soundtwotone.md)
- [StarTwoTone](ant-design-icons-startwotone.md)
- [StopTwoTone](ant-design-icons-stoptwotone.md)
- [SwitcherTwoTone](ant-design-icons-switchertwotone.md)
- [TabletTwoTone](ant-design-icons-tablettwotone.md)
- [TagsTwoTone](ant-design-icons-tagstwotone.md)
- [TagTwoTone](ant-design-icons-tagtwotone.md)
- [ThunderboltTwoTone](ant-design-icons-thunderbolttwotone.md)
- [ToolTwoTone](ant-design-icons-tooltwotone.md)
- [TrademarkCircleTwoTone](ant-design-icons-trademarkcircletwotone.md)
- [TrophyTwoTone](ant-design-icons-trophytwotone.md)
- [UnlockTwoTone](ant-design-icons-unlocktwotone.md)
- [UpCircleTwoTone](ant-design-icons-upcircletwotone.md)
- [UpSquareTwoTone](ant-design-icons-upsquaretwotone.md)
- [UsbTwoTone](ant-design-icons-usbtwotone.md)
- [VideoCameraTwoTone](ant-design-icons-videocameratwotone.md)
- [WalletTwoTone](ant-design-icons-wallettwotone.md)
- [WarningTwoTone](ant-design-icons-warningtwotone.md)

</details>

## Similarity

```mermaid
quadrantChart
    title Icon
    x-axis Less similar --> More similar
    y-axis Scores lower --> Scores higher
    Icon · ant-design/icons: [0.93, 0.50] radius: 8, color: #1a7f37
    Icon · ant-design/icons: [0.81, 0.51]
    AccountBookFilled: [0.81, 0.46]
    AccountBookOutlined: [0.81, 0.46]
    AccountBookTwoTone: [0.81, 0.46]
    AimOutlined: [0.81, 0.46]
    AlertFilled: [0.81, 0.46]
    AlertOutlined: [0.81, 0.46]
    AlertTwoTone: [0.81, 0.46]
```

The most similar is Icon · @ant-design/icons. Further right is more similar; higher scores more than this component.

| Component | Package | Framework | Score | Alike | Different |
| :--- | :--- | :--- | ---: | :--- | :--- |
| [Icon · @ant-design/icons](ant-design-icons-es-components-antdiconlight-icon.md) | @ant-design/icons | React | 73.8 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | — |
| [AccountBookFilled](ant-design-icons-accountbookfilled.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only AccountBookFilled can show content. |
| [AccountBookOutlined](ant-design-icons-accountbookoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only AccountBookOutlined can show content. |
| [AccountBookTwoTone](ant-design-icons-accountbooktwotone.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only AccountBookTwoTone can show content. |
| [AimOutlined](ant-design-icons-aimoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only AimOutlined can show content. |
| [AlertFilled](ant-design-icons-alertfilled.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only AlertFilled can show content. |
| [AlertOutlined](ant-design-icons-alertoutlined.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only AlertOutlined can show content. |
| [AlertTwoTone](ant-design-icons-alerttwotone.md) | @ant-design/icons | React | 70.7 | Both are images. Both can appear only sometimes, and have an image that can take focus, be pressed and carry a label. | Only AlertTwoTone can show content. |

## What could not be checked

- **Tests exist, Interaction tests, Accessibility tests, Edge-case tests, Visual regression baseline.** Not checked, because Rhodist does not read an installed package's tests: most packages are published without them. This does not affect the score.
- **Usage examples, Valid examples, Documented states, Changelog, Usage guidance.** Not checked, because Rhodist does not read an installed package's README, changelog or stories: many packages are published without them. This does not affect the score.
- **Dependency tree size.** Not checked, because the repository has no lockfile Rhodist could read. This does not affect the score.
- **Known vulnerabilities.** Not checked, because at least one of its dependencies could not be looked up in GitHub's advisory database. This does not affect the score.
