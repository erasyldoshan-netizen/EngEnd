# EngEnd components

All components live in Figma file `6jqS0JyFSslX7tG6YOUc1i`, page "Design System". Each is a COMPONENT_SET.
Use the node id with `figma.getNodeByIdAsync(id)` in the same file, then `defaultVariant.createInstance()` and `setProperties({...})`. For another file, import by key with `figma.importComponentByKeyAsync(key)` (library must be published).

## 1. Core (use these first)
| Component | Node id | Key | Properties |
|---|---|---|---|
| Button / Web and mobile | 18:225 | ab1019e9a038317e9b824f5f709b75dc163caac5 | Label (text); Role = Primary, Secondary, Text, Destructive; Size = S, M, L; State = Default, Hover, Pressed, Focus, Disabled, Loading |
| Input / Field | 18:270 | 20073466d49a3d95cc1f7013fe44296c13800967 | Value (text); Type = Text, Password, Search; State = Default, Focus, Filled, Error, Disabled |
| Selection / Control | 18:329 | 559d7c9cd73d8c588b7c977041934364aea05f5d | Label (text); Type = Checkbox, Radio, Switch, Dropdown; State = Default, Selected, Focus, Disabled |
| Navigation / Web header | 28:165 | 88d31b271facc5ad05890fc4750625c073c8aa64 | Account (text); Mode = Guest, Learner |
| Navigation / Tabs | 28:52 | 2a951c3550b7b003c1c492103b8af22e5730291c | Title, Description (text); State = Home, Lessons, Review, Profile |
| Navigation / Footer | 28:61 | 9f0706264ba84a6900f660e31ed16969198cfacd | Title, Description (text); State = Guest, Learner |

## 2. EngEnd product components
| Component | Node id | Key | Properties |
|---|---|---|---|
| EngEnd / Course card | 32:228 | 8aa5a0af2af2be63f568b5bb222610789329619e | Title (text); Level = A1, A2, B1, B2; State = Available, Started, Complete, Saved, Loading, Unavailable |
| EngEnd / Plan card | 32:229 | a2cd54600c71a1283f6166cac38b37e32abbab74 | Offer = Free, Plus, Mentor; State = Default, Featured, Selected, Unavailable |
| EngEnd / Progress / Linear | 41:696 | 6d97da1dc1a5a5a9a587f3152f982110ff18dc94 | State = 0%, 20%, 40%, 60%, 80%, 100%, Loading, Paused, Error, Disabled |
| EngEnd / Progress / Ring | 41:758 | 1541f8f1696bd1faacd874a030ed35a071dae0a1 | same State values |
| EngEnd / Progress / Steps | 41:891 | 5e1e312d5cdb538532265c066d99fc23e8744477 | same State values |
| Content / Course card | 28:73 | d1c22823f33393def73b86946aa52cbde445b520 | Title, Description (text); State = New, Started, Complete |
| Content / List item | 28:85 | d3309a1191ca6c873265e4e1bff64e286ca696c2 | Title, Description (text); State = New, Saved, Review |
| Learning / Progress states | 28:196 | 8e690c615e4eb2fa8b8c265f5a28bb435274b529 | State = New, Started, Complete, Loading |
| Action button | 7:72 | d5a9db66be759682e1f20ee92a680e7e5b7bbf4c | Label (text); Role = Primary, Secondary, Quiet; State = Default, Pressed, Disabled |
| Quiz option | 7:86 | dd379b48a8bea3613e8d35098d70e09f50e1f90b | Label (text); State = Default, Selected, Correct, Incorrect, Disabled |
| Topic chip | 7:96 | d32ac83974ef2c6d72b4d8660e94b9ec3e6deada | Label (text); State = Default, Selected, Disabled |
| Feedback | 7:108 | fc4e392412e389b1d96bffed5225bbf8a905dee7 | Label (text); Tone = Success, Error, Review, Info |
| Lesson tile | 7:121 | ed1b37ff795121b837e19bedb1720238e44ad2b0 | Label (text); State = New, Review, Complete |
| Button (legacy) | 2:116 | 404a8556b9b0a60bf82e2984bca2229b10cd5bf0 | Label; Variant = Primary, Secondary, Disabled |
| Answer (legacy) | 2:117 | dfd47df356bec7fd8ec411a8aee2848ef2168995 | Label; State = Default, Selected, Incorrect |
| Progress (legacy) | 2:118 | f6b95520b769875b1d2a60f4807c358dac126294 | Step = 2, 5 |

Prefer the newer "Button / Web and mobile" over the legacy "Button" and "Action button" unless the screen is a quiz.

## 3. Feedback
| Component | Node id | Key | Properties |
|---|---|---|---|
| Feedback / Inline alert | 28:100 | c294906feffbb37eddbc3234950e03720ce5f387 | Title, Description; State = Info, Success, Warning, Error |
| Feedback / Toast | 28:112 | d7bd036088b8d095da7205c1e838b1c76a4bbee3 | Title, Description; State = Success, Error, Info |
| Feedback / Empty state | 28:124 | 665de5249c792f6e080751f226b4b934cb96ad8c | Title, Description; State = No results, No saved words, Offline |
| Feedback / Modal | 28:151 | ec8efc475efc739579a395c8af9a012392e57fa5 | Title, Description; State = Exit, Reset, Done |
| Drawer | 30:464 | 13745092fe2c77a41b78f95d729e337f5c49ddf4 | State = Left, Right, Focused, Read only |
| Message | 30:471 | 41b6fc4a9f6bf10c0b646a7c416aaad6da5f7a8e | State = Success, Error, Information, Muted |
| Notification | 30:482 | 809808e6b8555fbbc783806bdf472ea5401a66a3 | State = Reminder, Expanded, Unread, Read |
| Popconfirm | 30:493 | e88fb9bc21f2eb096c0427a263f8e8cd53b46285 | State = Trigger, Open, Focus, Disabled |
| Result | 30:504 | 5fad62a2976c8cbdd065aa50cc647f61a81d3925 | State = Pending, Success, Highlighted, Archived |

## 4. Navigation
| Component | Node id | Key | State values |
|---|---|---|---|
| Breadcrumb | 30:511 | 04015f9fe0992921917e70d981ab9bf9b84d7dd0 | Catalog, Course, Focus, Muted |
| Dropdown | 30:522 | 4ae26dbc9b97bbedfee0bdf6c45e06d05e1fd414 | Closed, Open, Focus, Disabled |
| Menu | 30:533 | f68fe713a4cffb8440592e00195289eaf2a25685 | Default, Expanded, Selected, Disabled |
| PageHeader | 30:542 | a702de512dcb796563688d4fdadcdc2341afd73d | Default, Detail, Highlight, Quiet |
| Pagination | 30:567 | 36e374134cf383854340aa5f2be1888a87b8a90b | Page 1, Page 2, Focus, Disabled |
| Steps | 30:586 | 4c5b97b82630c24529214ecaa34f123eee11f153 | Step 1, Step 2, Focus, Read only |

## 5. General and layout
| Component | Node id | Key | State values |
|---|---|---|---|
| Link | 30:50 | f9a02375e1906846292ac716fd5ab224f34cf891 | Default, Visited, Focus, Disabled |
| Divider | 30:59 | f3eb25ec972b03c88d8ea25dc3a98671f20f1bd6 | Section, Labeled, Strong, Subtle |
| Grid | 30:84 | cf3fcbb7cd30185e0a3675cd7ac4084174877290 | 12 columns, 6 columns, 12 highlighted, 6 highlighted |
| Layout | 30:94 | f8184b3f2e689a756a358387b17a47b42cb512f2 | Sidebar, Header, Sidebar emphasis, Header emphasis |
| Space | 30:105 | f3b90bd48f0c419c66bee852266845261107292d | 8 px, 16 px, 24 px, 32 px |

## 6. Data display
| Component | Node id | Key | State values |
|---|---|---|---|
| Avatar | 30:118 | 2d2b1f80ae92ec7dd57ce209a045deaeaa2528c1 | Learner, Mentor, Online, Inactive |
| Badge | 30:131 | 3f6e2d016c49d145430f4e6f38d4fa0864bf1f46 | Single digit, Double digit, Unread, Quiet |
| Calendar | 30:144 | 6dc838caec64e15f3abcb39d71b7c368936b0580 | This month, Next month, Focused day, Read only |
| Carousel | 30:157 | 3d1db3ced3abc970ae3c20a37eac0618e2a9541f | First slide, Second slide, Focused slide, Paused |
| Collapse | 30:166 | 1c225e8c0ecf138583895f3fa58405846d035f32 | Closed, Open, Focus, Disabled |
| Comment | 30:177 | 685f9054f3604ca21cd72062848d9412412ac3da | Teacher, Learner, Highlighted, Muted |
| Descriptions | 30:189 | 2e116e31ab97a4dc185f170b13abbdddae1f00ad | Minimal, With separators, Highlighted, Read only |
| Image | 30:200 | ce0a27c1c6b90f787e3eddbfc20a073c50627bf0 | Lesson cover, Topic cover, Selected, Unavailable |
| Statistic | 30:209 | 1c4a75022ec1d03c31fa0f6e362a947e6e9ccdea | Words, Lessons, Highlighted, Muted |
| Table | 30:221 | 637929c5b7714cadc1f4474a6614783c3690c789 | Plain, Divided, Selected row, Read only |
| Tag | 30:230 | 28bec3d92ff8f81ee40416d3c4a1cfbdc90b2bf8 | Level, Topic, Selected, Disabled |
| Popover | 30:241 | 06797b832e8111509a66f55c2ac6c6a84b632fde | Trigger, Open, Focus, Disabled |
| Timeline | 30:252 | a6273f46b1b85b92a4c8ad03ea4d4b0e30036b57 | Current, History, Highlighted event, Muted event |
| Tooltip | 30:263 | a42342c4d5e9eff8296f1df8b04b43c97df31eb1 | Trigger, Visible, Focus, Disabled |
| Tree | 30:274 | 0b4e255fadd8e88590bdd46d7650e63c15e00a86 | Collapsed, Expanded, Selected, Disabled |

## 7. Data entry
| Component | Node id | Key | State values |
|---|---|---|---|
| AutoComplete | 30:289 | a4073f55e797bb7e0703076bfe6773b5708a2fa7 | Typing, Suggestions, Focus, Disabled |
| Cascader | 30:300 | dca4f826abc8d01545ec0d8a9f1ea5ea45935aae | Closed, Expanded, Focus, Disabled |
| ColorPicker | 30:317 | f0a09ab1bdd3bda357019e60d2167c7587c83890 | Cobalt, Indigo, Focus, Disabled |
| DatePicker | 30:330 | 88f94de61fd7e6111d2ddbad242ad4297a6f7278 | This month, Next month, Focus, Disabled |
| Form | 30:343 | 0ed8db8561214911badc605ad9f5ad2a432b8e47 | Default, Filled, Focus, Disabled |
| InputTag | 30:352 | 44284f6adee74a6d554043ca73b672a533710b53 | Topic one, Topic two, Focus, Disabled |
| Input Number | 30:361 | ee050690c2def7ae48efd9d2b3f6d8ce7f79b345 | Minimum, Custom value, Focus, Disabled |
| Mention | 30:372 | b4c78caa1df7b92c3568ddc4a78b4679eb3fc56d | Typing, Suggestions, Focus, Disabled |
| Rate | 30:379 | f881ca804ec382617f7f087beaaed3f0eba65877 | Three stars, Five stars, Focus, Disabled |
| Select | 30:390 | 731ec63cf1ab73fae8926b8a15a2e64b6edfdbf8 | Closed, Expanded, Focus, Disabled |
| Slider | 30:403 | 80bb130b6bfa0ffda4a9106c98c2088bf826db79 | 40 percent, 80 percent, Focus, Disabled |
| TimePicker | 30:414 | 33009014e0e8700118afecee777410da76e2c8e2 | Closed, Expanded, Focus, Disabled |
| Transfer | 30:429 | 4820c45ff4ad84dec7a249fec3e57ee5542b7de1 | Default, Selected, Focus, Disabled |
| Tree Select | 30:440 | 2e537f659eac8c810b3f511faebe644f1d45ef87 | Collapsed, Expanded, Focus, Disabled |
| Upload | 30:449 | 708180648b89bc0598f46efbb58ec68ff155cb3d | Empty, Uploaded, Focus, Disabled |

## Measured visuals of core components
- Button: height S32 / M40 / L48, radius 8, padding-x 12, gap 8. Primary fill `cobalt`; Secondary fill `blueWash` + stroke `cobalt`; Text no fill; Destructive fill `danger`; Disabled fill `border`.
- Input: height 48, radius 8, fill `surface`, stroke `border` 1. Error: fill `error`, stroke `danger`.
- Course card (EngEnd): 322x172, radius 8, padding 16, fill `blueWash`.
- Quiz option: radius 12, padding 12, Correct = fill `successWash` + stroke `success`.
