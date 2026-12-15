# Microsoft Store submission for Asgard Brigitte

## December 15, 2026 — 1.0.25 submitted

[Version 1.0.25](https://github.com/BenLampson/Asgard.Brigitte.Desktop/tree/v1.0.25) adds **Settings → Projects I follow** for online workspaces. The default includes future projects. Custom selections apply to the current account on this device. Unfollowed projects retain only their picker entry.

Partner Center reports Submission 25 (`1152921505702716450`) is in certification, with publishing set to start on approval. English and Simplified Chinese release notes were saved and earlier packages retained. Store availability and installation of the Store-signed upgrade have yet to be verified.

The x64 MSIX `1.0.25.0` has SHA-256 `75e5e5deb5a314ae1a4eba637408628886ffd7ce8fdaca918dee17bd8ced7484`. All 317 local desktop tests and [CI](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/49503929532) passed.

## November 15, 2026 — 1.0.24 submitted

Version `1.0.24.0` updates the individual and batch repair prompts in local workspaces. When recommending a blocked status, the AI is asked to identify the blocker, the person or role and action needed, how to verify and report completion, and where to resume.

Partner Center confirmed Submission 23 was published. The new x64 MSIX was **Validated** and formally submitted as Submission 24 (`1152921505702406897`). The update is **In certification / pre-processing** and will begin publishing after certification. English and Simplified Chinese release notes were saved. The existing product configuration, reviewer information and older packages were retained.

The unsigned package was built locally from [source tagged v1.0.24](https://github.com/BenLampson/Asgard.Brigitte.Desktop/tree/v1.0.24), commit `e35c957bd7c21b55320a3f28d6d520bfe0604daf`, with SHA-256 `30c60a7350ad52c5ce4f923f8fc0a197a5da0425fcd3dcd68b84c478d45a4a1f`. All 315 local tests and the [Windows/Linux CI tests and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/43674772357) passed. The package's identity, version, file integrity and both prompt languages were verified. Store-signed installation and upgrade and the [optional local Windows App Certification Kit check](https://learn.microsoft.com/en-us/windows/msix/package/packaging-uwp-apps#validate-your-app-package-locally) were not run. Local evidence: `publish/store/1.0.24.0/store-submitted.jpg`.

## November 12, 2026 — 1.0.23 submitted

Version `1.0.23.0` adds pagination and interactive status, priority, component, reporter, and daily submission charts to the offline HTML bug report. Report timestamps and daily counts use the exporting device's local time zone. The online workspace also shows project creation and invitation actions according to account permissions.

Partner Center confirmed Submission 22 was published. The new x64 MSIX was accepted as **Validated**, and Submission 23 (`1152921505702384662`) is **In certification / pre-processing**. Publication is configured to begin after certification. The English and Simplified Chinese release notes and the existing `runFullTrust` explanation were updated. Version 1.0.22 and earlier packages were retained.

The x64 MSIX was built locally from [source tagged v1.0.23](https://github.com/BenLampson/Asgard.Brigitte.Desktop/tree/v1.0.23), commit `d0c2dc483eeae31115a441754836abe8d74c81e6`, and its SHA-256 is `44a6031117f12d12de1b12b052585a6a8e61b26307d38eb11e3629f842f0ad2e`. All 315 local Release tests and [Windows/Linux CI and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/43178276478) passed. Pagination, chart filters, and local date grouping were exercised in Edge with network access disabled. Store-signed installation and upgrade and Windows App Certification Kit were not performed. Local evidence: `publish/store/1.0.23.0/store-submitted.jpg`.

## November 6, 2026 — 1.0.22 submitted

Version `1.0.22.0` combines the colored priority arrows with the existing card attachment count, project storage usage and permanent attachment deletion. Microsoft Store Submission 22 (`1152921505702334521`) was formally submitted and is in certification pre-processing. Publication is configured to begin immediately after certification; Store availability has not yet been confirmed. Version 1.0.21 and all historical packages were retained.

The x64 Store upload package was built locally from clean, pushed source `f48175fa9cc2783d862dfff907f6e2fa9e933d77`; SHA-256 `e731bb4ed7bb9808ec749d09eb9630d81f4abc6a8483d6818171dcf5c18d1971`. All 305 local tests and [Windows/Linux CI and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/42236402623) passed. The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.22) provides the unsigned Store upload package, portable ZIP, checksums and source manifest; remote digests match local assets. Store-signed installation and upgrade, Windows App Certification Kit, and native visual acceptance were not performed.

## November 6, 2026 — 1.0.21 submitted

Version `1.0.21.0` added online project storage usage, quota display and permanent attachment deletion confirmation. Submission 21 (`1152921505702328897`) was formally submitted and subsequently confirmed published. The x64 Store upload package was built from source `d46c91f0d99d3773f54fc5d4e94898eac1f3a7b5`, with SHA-256 `66c1b52531825810a787cfe25e673b263a6f9b6f5fde45e8fe7118a2f339e7ef`. All 305 local tests and [Windows/Linux CI and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/42150615479) passed. The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.21) includes the portable ZIP, unsigned Store upload package, checksums and source manifest. Store-signed installation and upgrade, Windows App Certification Kit, and native visual acceptance were not performed.

## November 5, 2026 — 1.0.20 submitted

Version `1.0.20.0` updates BUG board cards with a paperclip attachment count, removes the assignee, and uses a green priority icon. Submission 20 (`1152921505702324284`) has been submitted and is in certification pre-processing. Publication is configured after certification; Store availability is not yet confirmed.

The MSIX was built from commit `6ff877c292b52ce857044eaffddad0e09bc02aa6` with SHA-256 `79754930d5b7f2493cef12ae8f9a8673a6028dc104c2553aa2aa833de350595d`. All 303 local tests and the [Windows/Linux CI tests and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/42037083995) passed. Windows App Certification Kit and Store installation and upgrade were not tested. The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.20) contains the portable ZIP, unsigned Store upload package, checksums and source manifest; the uploaded artifact digests match the local files. See the [release notes](../../docs/releases/v1.0.20.md).

## November 4, 2026 — 1.0.19 submitted

Version `1.0.19.0` opens PNG, JPEG, GIF and WebP attachment previews in the system default application. Partner Center confirmed Submission 18 was published. The new x64 MSIX was accepted as **Validated** and submitted as Submission 19 (`1152921505702315739`). The status is **In certification / pre-processing**; publication is set to begin immediately after certification. This does not yet confirm that 1.0.19 is available to customers.

The English and Simplified Chinese release notes, `runFullTrust` explanation and private reviewer instructions were updated. Automatic removal of 1.0.18 was cancelled, retaining historical packages. The existing `runFullTrust` warning remains subject to Microsoft certification; no capability was added.

The Store package was built locally from clean, pushed commit `ce27b0ad6f2e20fb9ff33ca0f40d033501af070e`, tag `v1.0.19`. `Asgard.Brigitte.Desktop_1.0.19.0_x64.msix` is 121372915 bytes with SHA-256 `a2fc3cc94eedfd5dcf50cea38ad4c91ca07da730a2b9a4ccf90a69535eb3afb3`. The package identity, version, architecture, languages and matching published assemblies were checked. All 301 local Core/UI tests and [Windows/Linux CI tests and the Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41859787967) passed. Store-signed installation and upgrade, Windows App Certification Kit, actual default-app launch, and macOS build/runtime were not tested. The optional symbol package was not generated because `mspdbcmf.exe` was unavailable.

## November 3, 2026 — 1.0.18 submitted

Version `1.0.18.0` fixes board lanes at 240 CSS pixels, so resizing a window reveals more lanes without widening them. Partner Center showed Submission 17 was published. The new x64 MSIX was accepted as **Validated** and formally submitted as Submission 18 (`1152921505702306917`). The status is **In certification / pre-processing**, with publication set to begin immediately after certification; customer availability of 1.0.18 is not yet confirmed.

English and Simplified Chinese release notes and the existing `runFullTrust` explanation were updated. Automatic removal of 1.0.17 was cancelled, preserving the historical packages; existing listing details, availability, age ratings and private reviewer information were retained. The existing `runFullTrust` warning remains subject to Microsoft certification; no capability was added. Local evidence: `publish/store/1.0.18.0/store-submitted.jpg`.

The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.18) provides the Windows x64 portable ZIP, unsigned Store-upload MSIX, checksums and source manifest. Both artifacts were built locally from clean, pushed commit `0157decdd2d48177a6302073d4169d94d169a07e`; the MSIX is 121367679 bytes with SHA-256 `3957d445e42966cf9319b16bfa065f3119ba64cbc84a85aae8f3c8da5d4f8940`. Identity, version and matching packaged CSS/UI/Core assemblies were checked. All 289 local Core/UI tests, browser checks for resizing, single-status filtering, lane dragging and the scrollbar, and the [Windows/Linux CI tests and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41664196493) passed. Store-signed installation/upgrade, Windows App Certification Kit and native desktop acceptance were not tested; the optional symbol package was not generated because `mspdbcmf.exe` was unavailable. See the [release notes](../../docs/releases/v1.0.18.md).

## November 3, 2026 — 1.0.17 submitted

Version `1.0.17.0` enlarges the board scrollbar and keeps the bottom of the workspace visible when update reminders or warnings appear. Partner Center showed Submission 16 was published. The x64 MSIX for this update was accepted as **Validated** and formally submitted as Submission 17 (`1152921505702300983`). The status is **In certification / pre-processing**, with publication set to begin immediately after certification; customer availability of 1.0.17 is not yet confirmed. Partner Center displays the submission's last-modified date as November 2.

English and Simplified Chinese release notes and the existing `runFullTrust` explanation were updated. Automatic removal of 1.0.16 was cancelled, preserving the historical packages; other listing details, availability, age ratings and private reviewer information were retained. The existing `runFullTrust` warning remains subject to Microsoft certification; no capability was added. Local evidence: `publish/store/1.0.17.0/store-submitted.jpg`.

The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.17) provides the Windows x64 portable ZIP, unsigned Store-upload MSIX, checksums and source manifest. Both artifacts were built locally from clean, pushed commit `ff82d4a4f2b577a29550551d2d5bc5355799a5b6`; the MSIX is 121367714 bytes with SHA-256 `f42c525b9523345e5b53a30c5aee95edbc24354660695ab4448ff4c07cb04e80`. Identity, version and matching packaged CSS/UI/Core assemblies were checked, and GitHub's artifact digests match. All 289 local Core/UI tests, real-mouse browser checks, and the [Windows/Linux CI tests and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41548505717) passed. Store-signed installation/upgrade, Windows App Certification Kit and native desktop acceptance were not tested; the optional symbol package was not generated because `mspdbcmf.exe` was unavailable. See the [release notes](../../docs/releases/v1.0.17.md).

## November 2, 2026 — 1.0.16 submitted

Version `1.0.16.0` restores saved online sessions automatically at startup. Partner Center confirmed Submission 15 (`1.0.15`) is published. The x64 MSIX for this update was accepted as **Validated** and formally submitted as Submission 16 (`1152921505702297602`). The status is **In certification / pre-processing**, with publication set to begin immediately after certification; customer availability of 1.0.16 is not yet confirmed.

English and Simplified Chinese release notes and the corresponding welcome-page descriptions were saved. Automatic removal of 1.0.15 was cancelled, retaining the earlier packages; existing pricing, availability, screenshots, age ratings and private reviewer information were preserved. The existing `runFullTrust` warning remains subject to Microsoft certification, and its explanation was updated for this release. Local evidence: `publish/store/1.0.16.0/store-submitted.jpg`.

The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.16) provides the Windows x64 portable ZIP, unsigned Store-upload MSIX, checksums and source manifest. Both artifacts were built locally from clean, pushed commit `9112b1bbb24e463e6b763ba960e815a273ee9969`; the MSIX is 121367545 bytes with SHA-256 `46f790d57c7b5b64a480f5ca170af6be34443c724c4ac34db480980f8b88e23e`. Identity, version and matching packaged UI/Core assemblies were checked, and GitHub's artifact digests match. All 289 local Core/UI tests and the [Windows/Linux CI tests and Windows MAUI build](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41464072290) passed. Store-signed installation/upgrade, Windows App Certification Kit and live online login were not tested; the optional symbol package was not generated because `mspdbcmf.exe` was unavailable. See the [release notes](../../docs/releases/v1.0.16.md).

## November 2, 2026 — 1.0.15 submitted

Version `1.0.15.0` fixes status-history ordering. Its locally built x64 MSIX was checked for the registered identity and matching portable Core assembly; SHA-256 `5a475bfcfe7c25707f9161aaa50267ab0d8b356647f0d257a88a2dd7cc0d2aeb`. The [portable release, Store-upload package, checksums and source manifest](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.15) are built from clean, pushed commit `850540efbee730589ef9673ee009468d602f87bd`; local Core/UI tests and Windows/Linux CI passed.

Partner Center confirmed Submission 14 (1.0.14) is published. Version 1.0.15.0 was accepted as Validated and formally submitted as Submission 15 (1152921505702296769). The status is In certification / pre-processing, with publication set to begin immediately after certification; Store availability of 1.0.15 is not yet confirmed. English and Simplified Chinese release notes were saved, automatic removal of 1.0.14 was cancelled, and all historical packages and existing listing details were retained. The existing runFullTrust warning remains subject to certification; no capability was added. Local evidence: `publish/store/1.0.15.0/store-submitted.jpg`. See the [1.0.15 release notes](../../docs/releases/v1.0.15.md).

## November 2, 2026 — 1.0.14 submitted

Partner Center confirms Submission 13 (`1.0.13`) is published. Version `1.0.14.0` was accepted as **Validated** and formally submitted as Submission 14 (`1152921505702294496`). The status is **In certification / pre-processing**; the page says publication starts immediately after certification. Store availability of 1.0.14 is not yet confirmed.

English and Simplified Chinese release notes were saved. Automatic removal of the previous package was cancelled, preserving the historical packages. Existing screenshots, price and availability, age ratings, and private reviewer information were retained. The existing `runFullTrust` warning remains subject to Microsoft certification; no new capability was added. Local evidence: `publish/store/1.0.14.0/store-submitted.jpg`.

The x64 Store MSIX was built locally from clean, pushed commit `03c386772f87cb27ca040cce36ca93d4b24e14bc`, tagged `v1.0.14`; it is 121366853 bytes with SHA-256 `f1aad44f23f8adc56b88829f618344bd6a0d5d552ca763749dd079574bb658cf`. Its package identity, publisher and version were checked. The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.14) includes the portable ZIP, unsigned MSIX, checksums and source manifest. All 284 local Core/UI tests and the local Windows Store and portable builds passed; [source CI](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41406916450) contains the Windows and Linux test results. Store-signed installation or upgrade, WACK and native desktop acceptance were not performed; the optional symbol package was not generated because `mspdbcmf.exe` was unavailable. See the [release notes](../../docs/releases/v1.0.14.md).

## November 2, 2026 — 1.0.13 submitted

Partner Center confirms Submission 12 (`1.0.12`) is published. Version `1.0.13.0` was accepted as **Validated** and formally submitted as Submission 13 (`1152921505702292747`). The status is **In certification / pre-processing**; the page says publication starts immediately after certification. Store availability of 1.0.13 is not yet confirmed.

English and Simplified Chinese release notes were saved. Automatic removal of the previous package was cancelled, preserving the historical packages. Existing screenshots, price and availability, age ratings, and private reviewer information were retained. The existing `runFullTrust` warning remains subject to Microsoft certification; no new capability was added. Local evidence: `publish/store/1.0.13.0/store-submitted.jpg`.

The x64 Store MSIX was built locally from clean, pushed commit `f5bef81259e20c26a4b10d9f043dc2ca409322a1`, tagged `v1.0.13`; it is 121365478 bytes with SHA-256 `004430fce9c1d66a3795ad3cde211ab5475b291a61f91ac04853abc6e52f7a54`. Its package identity, publisher and version were checked. The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.13) includes the portable ZIP, unsigned MSIX, checksums and source manifest. All 272 local Core/UI tests, local Windows builds, a browser-based component check and [Windows/Linux CI](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41383176509) passed. Store-signed installation or upgrade, WACK and native desktop acceptance were not performed; the optional symbol package was not generated because `mspdbcmf.exe` was unavailable. See the [release notes](../../docs/releases/v1.0.13.md).

## October 31, 2026 — 1.0.12 submitted

Partner Center confirms Submission 11 (`1.0.11`) is published. Version `1.0.12.0` was submitted as Submission 12 (`1152921505702285062`), with pre-processing in progress and publication set to begin after certification. Store availability of 1.0.12 has not yet been established.

The x64 package was accepted as **Validated**, with the existing `runFullTrust` warning subject to Microsoft certification. English and Simplified Chinese release notes were saved. Automatic removal of the previous package was cancelled; all historical packages remain in the submission. Existing screenshots, availability, age ratings and private reviewer information were retained. Local evidence: `publish/store/1.0.12.0/store-submitted.png`.

The x64 Store MSIX was built locally from clean, pushed commit `017a562836132b8dd047448968611f519b6bb6e2`; it is 121361431 bytes with SHA-256 `ad227fd404fdbdef52c73dd10ede2bd5fe4cf0543854e1013e285c1ef17cc11d`. Its identity, version and packaged settings stylesheet were checked. The [GitHub release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.12) includes the portable ZIP, unsigned MSIX, checksums and source manifest. Local Core/UI tests (270), Windows build, interactive browser checks and [Windows/Linux CI](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41209116060) passed. Store-signed installation/upgrade, WACK and native window visual acceptance were not performed.

## October 31, 2026 — 1.0.11 submitted

Partner Center confirms Submission 10 (1.0.10) is published. Version `1.0.11.0` has been formally submitted as Submission 11 (`1152921505702283666`), and the page shows **In certification / pre-processing**. Publication starts immediately after certification; this does not yet confirm customer availability of 1.0.11.

The x64 MSIX was accepted as **Validated** and ranked first. English and Simplified Chinese release notes were saved; the automatic removal of older packages was cancelled and all historical packages remain in the submission. Existing screenshots, availability, age rating and private reviewer information were retained. The existing `runFullTrust` validation warning remains subject to certification; no new capability was added.

The Store and portable packages were built locally from clean, pushed source `81a690950c2ea057261d2d7c463e507099311437`. The MSIX is 121341247 bytes; SHA-256 `12b2dab84fc4015c3dca2d71a2137474fe3947e2632693747a4edebea047e017`. All 266 local Core/UI tests, the local Windows Release build and [source CI](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41183853289) passed. Browser checks exercised lane reorder, copy and persistence, record collapse, and light/dark layouts. Store-signed installation/upgrade, WACK and native MAUI/WebView2 runtime acceptance were not performed. The optional symbol package was not generated because `mspdbcmf.exe` is unavailable.

Portable ZIP, unsigned Store upload MSIX, checksums and source manifest are provided in the [GitHub 1.0.11 release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.11). See the [1.0.11 release notes](../../docs/releases/v1.0.11.md).

## October 30, 2026 — 1.0.10 submitted

Partner Center confirms Submission 9 (1.0.9) is published. Version `1.0.10.0` adds readable repair summaries with complete technical handoff details, preserves ordinary Markdown line breaks, and includes direct card dragging into Closed from any status with a required explanation. The x64 MSIX is **Validated** and ranked first. Submission 10 (`1152921505702276197`) was formally submitted on October 30 and shows **In certification / pre-processing**, with publication immediately after certification. This does not establish customer availability of 1.0.10 yet.

English and Simplified Chinese release notes were saved. Automatic removal of 1.0.9 was cancelled, and every older package was retained. Existing screenshots, price/availability, age ratings and private reviewer information were retained. The existing `runFullTrust` validation warning remains subject to certification; no new capability was added.

Clean, pushed package source: `056f6e5a075872237f01020c3bef91a77c6159fb`, tag `v1.0.10`. MSIX: `Asgard.Brigitte.Desktop_1.0.10.0_x64.msix`, 121271591 bytes, SHA-256 `8a8efa4f309e171762ed71eaf15f567050bb995525c9d67508b8282982b593ea`. All 246 local Core/UI tests, Windows Store and portable builds, package identity and payload checks passed. The source commit's [GitHub CI run](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/41029730595) passed. Store-signed installation/upgrade, WACK and native MAUI/WebView2 runtime acceptance were not performed for this candidate. The optional symbol package was not generated because `mspdbcmf.exe` is unavailable.

Local evidence: `publish/store/1.0.10.0/store-submitted.jpg` and `candidate.json`. Portable ZIP, unsigned Store upload package, checksums and source manifest are provided in [GitHub Release 1.0.10](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.10). See the [1.0.10 release notes](../../docs/releases/v1.0.10.md).

## October 29, 2026 — 1.0.9 submitted

Partner Center confirms Submission 8 (1.0.8) is published. Version `1.0.9.0` adds direct bug-card status dragging, automatic short-lived work locks, and a dedicated **View details** button. Its x64 MSIX was accepted as **Validated** and ranked first. Submission 9 (`1152921505702269363`) was formally submitted on October 29 and now shows **In certification / pre-processing**, with publication immediately after certification. This does not confirm that 1.0.9 is available to customers yet.

English and Simplified Chinese release notes were saved. All older packages, including 1.0.8, were retained by cancelling automatic removal. Existing screenshots, price/availability, age ratings and private reviewer information were retained. The existing `runFullTrust` validation warning remains subject to Microsoft certification; no new capability was added.

Clean, pushed package source: `8e71b4242fbdc1dd2d048bb0e0cc7776ebb66148`, tag `v1.0.9`. MSIX: `Asgard.Brigitte.Desktop_1.0.9.0_x64.msix`, 121270773 bytes, SHA-256 `12745b2a9fc56ce2b6af8b9f26a9353decb540fa4f2d762a1943368566690a58`. All 221 local Core/UI tests, Windows Release build and real-component browser checks passed. The source commit's [GitHub CI run](https://github.com/BenLampson/Asgard.Brigitte.Desktop/actions/runs/40904851816) also passed the Windows and Linux Core/UI test jobs and the Windows MAUI build. Store-signed installation/upgrade, WACK and native MAUI/WebView2 runtime acceptance were not performed for this candidate. The optional symbol package was not generated because `mspdbcmf.exe` is unavailable.

Local evidence: `publish/store/1.0.9.0/store-submitted.jpg` and `candidate.json`. See the [1.0.9 release notes](../../docs/releases/v1.0.9.md). This desktop release made no production service or database changes.

## October 23, 2026 — 1.0.7 submitted

Partner Center confirms Submission 6 (1.0.6) is published. Version `1.0.7.0` fixes desktop lane dragging using pointer capture and adds a floating full-column shadow, original-position placeholder and insertion marker. The new x64 MSIX is **Validated** and ranks first. Submission 7 (`1152921505702211089`) was formally submitted and now shows **In certification / pre-processing**, with publication immediately after certification. This is not confirmation that 1.0.7 is available to customers yet.

English and Simplified Chinese release notes were saved. All older packages were retained by canceling the automatic removal of 1.0.6; screenshots, price/availability, age ratings and private reviewer information were retained. The existing `runFullTrust` warning remains subject to certification.

Clean source: `b038d8edcc21baa17cd19f38caaffede89370ba6`, tag `v1.0.7`. Local MSIX: `Asgard.Brigitte.Desktop_1.0.7.0_x64.msix`, 115757646 bytes, SHA-256 `501c716d4f9361cc47a271b6898ef9fbac8d936d15312805148ef761370bbde7`. All 195 Core/UI tests and repeatable real-mouse browser regression checks passed. An unpacked MAUI/WebView2 window successfully reordered lanes in a separate synthetic local project. Store installation/upgrade and WACK were not performed. See [1.0.7 release notes](../../docs/releases/v1.0.7.md).

Evidence: `publish/store/1.0.7.0/store-submitted.jpg` and `candidate.json`. Portable ZIP, unsigned Store upload package, checksums and source manifest are available in the [GitHub 1.0.7 release](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.7). No production service or database changes were made.

## October 23, 2026 — 1.0.6 submitted

Partner Center confirms Submission 5 is published. Version `1.0.6.0` was uploaded, accepted as **Validated**, and formally submitted as Submission 6 (`1152921505702209958`). Current status is **In certification / pre-processing**. The page confirms publication begins immediately after certification; this is not confirmation of customer availability yet.

The update adds direct lane-header dragging with insertion markers and edge scrolling, keyboard/reset controls, preserved device preferences, and hidden empty legacy lanes and filters. Both English and Simplified Chinese release notes were saved. All older packages, existing screenshots, availability, age ratings, and reviewer information were retained. The existing `runFullTrust` capability still produces the usual validation warning; no new capability was requested.

The final MSIX was rebuilt locally from clean, pushed source `09ea4835dcf7ea5b4a80aa4baa8ff746da812c5f`. Size: 115757018 bytes. SHA-256: `94989d53040fd313586d5dfefe13691670c1af91d90981bd02dca70b64042ee5`. All 195 client tests passed. Local proof: `publish/store/1.0.6.0/store-submitted.png`. See [1.0.6 release notes](../../docs/releases/v1.0.6.md) for validation and upgrade limits.

## October 22, 2026 — 1.0.5 submitted

Partner Center confirmed Submission 4 is published. Version `1.0.5.0` was uploaded and validated, then formally submitted as Submission 5 (`1152921505702198725`). The returned status is **In certification**; the page explicitly confirms publication begins immediately after certification. This is not confirmation that 1.0.5 is already available to customers.

The new x64 package is ranked first. English and Simplified Chinese release notes were updated for local lane ordering, multiple-status filtering and styling fixes, deployment/human-verification workflow, client capability/version identifiers, and repair/MCP guidance. Existing older packages, listing screenshots, availability, age ratings and reviewer information were retained.

Local Release MSIX: `Asgard.Brigitte.Desktop_1.0.5.0_x64.msix`, 115753099 bytes. SHA-256: `2e6f228b70422d1225daa6df330d40887cc692ef70dd381af24c70ed53050ec8`. Client tests: 180 passed. Local evidence: `publish/store/1.0.5.0/store-submitted.jpg`. No production service or database changes were made during this Store submission.

## October 21, 2026 — 1.0.4 submitted

Version `1.0.3.0` is available in Microsoft Store, confirmed by Partner Center and the installed Store-signed package. Version `1.0.4.0` adds device-local per-project notification rules. At approximately 17:03 Asia/Shanghai, Submission 4 (`1152921505702190079`) was formally submitted and shows **In certification / pre-processing**. The new x64 package is Validated and ranked first. Publication starts immediately after certification; 1.0.4 is not yet available through the Store.

English and Simplified Chinese release notes and the notification feature descriptions were saved. The runFullTrust explanation was refreshed within the 500-character limit. Existing screenshots, other listing content, price/availability, age ratings, and private reviewer access were retained. All older packages, including 1.0.3, were kept. No production service or database changes were made.

The portable ZIP, unsigned Store upload MSIX, checksums, and source manifest are published in [GitHub Release 1.0.4](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/tag/v1.0.4). Source commit: `eb0c8ab04c549b2f2e30021bd06644441e767079`. MSIX SHA-256: `7190f6ac22f2734d7811d695390994ad992f0be9337f7b326e1fa466fe4dda10`. See [release and upgrade notes](../../docs/releases/v1.0.4.md) for verification and remaining installation/WACK limits.

## October 19, 2026 — 1.0.2 update submitted

Partner Center confirms the existing product is available in Microsoft Store. Version `1.0.2.0` was uploaded, validated and formally submitted as Submission 2 (`1152921505702171873`) on October 19, 2026. At 23:20 Asia/Shanghai, the update is **In certification / pre-processing**: submission complete, pre-processing in progress, certification and publication not started. The UI confirms publication begins immediately after certification. This does not mean 1.0.2 is already available to customers. English and Simplified Chinese release notes describe the complete 15-status board and verified claimant identities. Existing screenshots, age ratings, runFullTrust justification and private reviewer credentials were retained; older packages were retained rather than deleted.

English listing: [store-listing.en.md](store-listing.en.md) · 简体中文商品页：[store-listing.zh-CN.md](store-listing.zh-CN.md)

This file contains public release information only. Never commit reviewer credentials, personal addresses, certificates, or access tokens. The service backend stays in its private repository.

## Registered product / 已登记产品

| Field / 字段 | Value / 值 |
| --- | --- |
| Name / 名称 | Asgard Brigitte |
| Type / 类型 | MSIX or PWA app / MSIX 或 PWA 应用 |
| Store ID | `9N5X2FD6C0XC` |
| Package/Identity/Name | `32960BenLampson.AsgardBrigitte` |
| Package/Identity/Publisher | `CN=7BDCFD81-1900-42BB-9976-ED316E4C3A15` |
| Package/Properties/PublisherDisplayName | `BenLampson` |
| Package family name | `32960BenLampson.AsgardBrigitte_jdr936f9yvnyt` |
| Initial package version / 首包版本 | `1.0.0.0` |
| Languages / 语言 | English (United States), Chinese (Simplified) / `en-US`, `zh-CN` |
| Architecture / 架构 | x64 |

Reserved and first submitted on October 17, 2026. That submission failed certification: the reviewer received `discovery_unavailable` before the credential form, leaving the primary workspace inaccessible (10.1.2.10 and 10.3.1). Version `1.0.1.0` adds complete local use without sign-in and was resubmitted on October 18, 2026. Partner Center now shows **In certification / pre-processing**. It is not yet certified or published. The assigned [Store URL](https://apps.microsoft.com/detail/9N5X2FD6C0XC) becomes useful after publication.

## Submission status / 提交状态

Updated October 18, 2026:

- **Price:** free (`0`) in all selected markets. Public discovery and publication after certification are selected.
- **Package:** `1.0.1.0`, x64, was uploaded and shows **Validated** in Partner Center. Package settings were saved with the new version ranked first. The rejected `1.0.0.0` package is retained but is not distributed because the newer package supports the same customers. Build, unpacked runtime acceptance and Partner Center validation are separate results; none establishes certification success. The `runFullTrust` capability remains subject to Microsoft approval.
- **Store listings:** English (United States) and Chinese (Simplified) descriptions, features and release notes were saved as local-first. Each listing now has six PNG screenshots: the original four 1600 × 900 component captures plus two actual native 1426 × 893 local-mode captures.
- **Privacy and support:** the updated English/Chinese privacy policies were published in public desktop commit `d7a051e`; both public documents returned HTTP 200 and contained the local-mode disclosure. Other desktop source changes remain in the local working tree. Private privacy requests use the policy email.
- **Age ratings:** the completed questionnaire was saved after the publisher confirmed the IARC terms and legal-age declaration. The generated ratings include Microsoft/IARC 12+, ESRB Teen, and PEGI Parental Guidance. The certificate ID is pending in Partner Center.
- **Certification:** the prior review completed October 17 with **Attention needed** because discovery failed before the credential form. New local-first instructions were saved in Additional Testing Info and checked after reopening; existing private credentials were retained. **1.0.1.0 was formally resubmitted on October 18 at approximately 14:35 Asia/Shanghai.** The returned UI shows **In certification**, submission complete, pre-processing in progress, certification/publication not started. Automatic publication after certification remains selected. Hourly follow-up in the current chat tracks important changes until publication.
- **Reviewer access:** an ordinary dedicated account and synthetic workspace are saved in Partner Center's private Credentials and Additional Testing Info sections. Service sign-in, project and bug creation, a reply, and a harmless attachment were exercised. Reviewer credentials must never be added to this repository.

已设置免费。`1.0.0.0` 的认证因 discovery 失败阻断工作区体验而失败。`1.0.1.0` 已通过包验证，双语介绍、每种语言六张截图及本机审核步骤已保存，原私密账号保留。两份公开隐私政策已更新。10 月 18 日约 14:35（北京时间）已正式重新提交，后台显示“正在认证 / 预处理”，通过后立即发布；当前仍未上架。

Runtime acceptance and online findings are recorded in [1.0.1 candidate notes](../../docs/releases/v1.0.1.md). The user chose unpacked execution without system security changes. Installation/upgrade and WACK remain unperformed. Updated local-mode privacy and data documentation accompanies this candidate.

The original four screenshots per language are captured from actual Razor components and production styles using fictional local fixtures. The two new local-mode images per language are native captures of the unpacked 1.0.1.0 executable using synthetic acceptance records. Neither set exposes a customer's workspace. Browse [English screenshots](../../docs/screenshots/en-US) and [中文截图](../../docs/screenshots/zh-CN). The published [1.0.0 screenshot ZIP](https://github.com/BenLampson/Asgard.Brigitte.Desktop/releases/download/v1.0.0/Asgard-Brigitte-1.0.0-store-screenshots.zip) contains only the original set.

## Properties / 属性

| Partner Center field | Suggested value / 建议填写 |
| --- | --- |
| Category / 类别 | Developer tools / 开发人员工具 |
| Subcategory / 子类别 | Utilities, if offered / 实用工具（如有此选项） |
| Accesses personal information / 是否访问个人信息 | Yes / 是 |
| Privacy policy URL / 隐私政策 URL | https://github.com/BenLampson/Asgard.Brigitte.Desktop/blob/main/PRIVACY.md |
| Chinese privacy policy / 中文政策 | https://github.com/BenLampson/Asgard.Brigitte.Desktop/blob/main/PRIVACY.zh-CN.md |
| App website / 网站 | https://github.com/BenLampson/Asgard.Brigitte.Desktop |
| Support URL / 支持 URL | https://github.com/BenLampson/Asgard.Brigitte.Desktop/issues/new/choose |
| Support documentation / 支持说明 | https://github.com/BenLampson/Asgard.Brigitte.Desktop/blob/main/SUPPORT.md |
| Privacy contact / 隐私邮箱 | cn.benlampson@gmail.com |
| System requirements / 系统要求 | Windows 10 version 1809 or later, x64; Microsoft Edge WebView2 Runtime. No account or internet is required for local use. Optional online collaboration requires a compatible service, account, and internet access. |

Do not invent telephone numbers, company addresses, hardware requirements, or mandatory consumer-law declarations. Enter account/legal information privately in Partner Center when it is actually required.

The client copies prompts and manages MCP credentials; it does not itself generate AI output. Answer any generative-AI declaration according to the wording shown by Partner Center and the actual submitted behavior. Do not declare camera, microphone, location, mixed-reality, Xbox, or broadcast requirements that the app does not use. The desktop package declares `runFullTrust` to run the MAUI/WinUI desktop process and provide windows, secure storage, a tray, local cache, file selection/save, and browser sign-in.

## Submission steps / 提交顺序

1. In the **Asgard Brigitte** product, start a submission. The intended price is **free**, with public availability in all selected markets. A source license does not determine the Store selling price.
2. Complete Properties with the URLs above. Add **English (United States)** and **Chinese (Simplified)** Store listings, using the two listing files. The product name stays Asgard Brigitte in both.
3. Build with the registered identity: `pwsh -NoProfile -File packaging/windows/publish-store.ps1 -SettingsPath packaging/windows/store-settings.public.json`. Upload the resulting `.msix` from `publish/store/1.0.1.0/packages/`. Never upload a preview-identity package. Preserve the old package and its report until the replacement is verified.
4. Supply real screenshots captured from this release in both languages using synthetic data. At least one desktop screenshot per listing is required; a useful set is board, details, editor, project invitations, and language settings. The current Microsoft documentation accepts desktop screenshots at 1366 × 768 or larger; follow the exact size and format validator in Partner Center. Do not upload mockups as if they were app screenshots.
5. Complete the age-rating questionnaire truthfully, including user-created text/images and communication features. The final rating is generated by the questionnaire; do not guess a rating from this document.
6. Use the local-first instructions below in **Notes for certification**. Local functionality needs no credentials. Keep dedicated online reviewer credentials only in the existing private fields, and verify optional online sign-in, access, synchronization, and attachments separately. Never put credentials in GitHub or public listings. Do not claim the previous discovery failure was resolved unless evidence establishes that.
7. Run the Windows App Certification Kit and installation/upgrade checks on a suitable test device. Review remaining Partner Center warnings, then choose the intended release timing and submit for certification.

The build script produces an unsigned upload package. Microsoft signs accepted Store packages; purchasing a signing certificate is not required just to submit MSIX to the Store. Separate signing is required for ordinary direct sideload distribution.

## Public reviewer instructions / 可公开的审核步骤模板

> Version 1.0.1.0 addresses the blocked primary workflow in the prior review by providing complete local use without an account, network access, or a server. On launch, select the primary “Use on this computer” button (Chinese: “本机使用”), not the optional “Sign in with Heimdall” action. Create a project, report a bug with Markdown, switch Board/List and filters, edit it, change status, add a reply/work log, add and preview or download a harmless attachment, and inspect history. Quit and reopen: the welcome page remains available, and choosing local use again restores the local data. Local records and attachment bodies remain on the device, separate from online workspaces, without automatic upload or merging. Settings → General → Language switches between English and 简体中文. Closing may minimize to the tray according to the saved preference; use Quit to end the process. Copying a repair prompt only copies text, without calling an AI model. Online collaboration is optional, requires network/service access, and is independently testable using the dedicated credentials supplied privately. The native desktop process, windows, tray, file pick/save and secure storage need `runFullTrust`. See `reviewer-notes.en.txt` for the paste-ready notes; do not add credentials to public files.

> 1.0.1.0 通过完整本机模式解除上次审核中核心功能被登录阻断的问题。启动后选择主按钮“本机使用”，无需账号、联网或部署服务；“使用 Heimdall 登录”为可选在线入口。创建项目和 BUG，检查 Markdown、看板/列表、搜索筛选、编辑、状态流转、回复/处理记录、附件添加及预览下载、操作历史。完全退出并重启后仍显示欢迎页，再选本机使用可继续读取记录和附件。本机数据与在线工作区分离，不自动上传或合并。设置中可切换中英文，托盘与退出行为依保存偏好执行。复制提示词仅复制文本，不调用 AI。可选在线协作需联网及服务可用，专用账号另存私密字段，独立验证。原生窗口、托盘、文件选择保存和安全存储需要 `runFullTrust`。

## Current Microsoft references / 官方参考

- [Create an app submission](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/create-app-submission?pivots=store-installer-msix)
- [Support and privacy information](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/support-info)
- [MSIX package requirements](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/app-package-requirements)
- [Screenshots and images](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/screenshots-and-images)
- [Microsoft Store policies](https://learn.microsoft.com/en-us/windows/apps/publish/store-policies)

Prepared October 17, 2026. Partner Center announces a policy update effective October 22, 2026; review the applicable version when submitting. Build success and these materials do not mean certification has passed.
