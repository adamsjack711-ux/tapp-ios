<p align="center">
  <img src="docs/new-design/wordmark.png" alt="Tapp" width="500">
</p>

<p align="center"><strong>Say it. Tapp moves.</strong><br>A voice assistant that moves through your iPhone apps for you.</p>

<p align="center">
  <a href="docs/new-design/README.md">See the new design</a> ·
  <a href="docs/new-design/slides/Tapp-New-Design.pptx">View the slides</a> ·
  <a href="docs/new-design/videos/Walkthrough.mp4">Watch the walkthrough</a> ·
  <a href="docs/DEVELOPMENT.md">Build Tapp</a>
</p>

<p align="center"><img src="docs/new-design/walkthrough.gif" alt="Tapp walkthrough: Ask, Plan, Hand-off, Move, Receipt" width="900"></p>

## The new design

Black and white, built from pixel blocks. You say it once, Tapp reads back the plan, then shrinks into the Dynamic Island and works inside your other apps. The Island never changes size: only its pixel icon changes, to show Tapp talking, listening, moving, clicking, typing or swiping. It asks before anything is paid or sent, and finishes with a receipt.

<table>
  <tr><th width="20%">Ask</th><th width="20%">Plan</th><th width="20%">Hand-off</th><th width="20%">Move</th><th width="20%">Receipt</th></tr>
  <tr>
    <td><img src="docs/new-design/screens/Ask.png" alt="Ask: hold to talk"></td>
    <td><img src="docs/new-design/screens/Plan.png" alt="Plan: Tapp reads back the steps"></td>
    <td><img src="docs/new-design/screens/Handoff.png" alt="Hand-off: Tapp shrinks into the Island"></td>
    <td><img src="docs/new-design/running.gif" alt="Now running: only the Island icon changes"></td>
    <td><img src="docs/new-design/screens/Receipt.png" alt="Receipt: what was done"></td>
  </tr>
</table>

*Rendered from the December 2026 design canvas, not recorded on a phone. Slides, videos and every screen are in [docs/new-design](docs/new-design/README.md).*

## Earlier: AppFusion (November 2026)

The first version, shown at AppFusion, took a spoken request, opened Spotify, entered “Daft Punk,” and checked the search results: [demo video](docs/appfusion/materials/tapp/demo-footage/Tapp-In-Action-Refined-Split.mp4) · [pitch deck](docs/appfusion/materials/tapp/Tapp-AppFusion.pptx).

## Start exploring

| If you want to… | Start here |
| --- | --- |
| See the new design | [Slides, videos, and screens](docs/new-design/README.md) |
| Understand the project | [AppFusion overview, pitch, and evidence](docs/appfusion/README.md) |
| Run or contribute to the app | [Mac and Windows development guide](docs/DEVELOPMENT.md) |
| Explore the visual direction | [Design library](design/README.md) |
| Review what was tested | [Consolidation status](docs/appfusion/STATUS.md) and [historical device checks](docs/appfusion/materials/tapp/README.md#verification-so-far) |
| Set up builds and distribution | [Cloud build guide](CI/README.md) |
| Report a beta issue | [In-app bug reporting](docs/DEVELOPMENT.md#reporting-a-bug-during-the-beta) |

## Repository map

| Location | Purpose |
| --- | --- |
| [PocketAgent/](PocketAgent/) · [PocketAgent.xcodeproj/](PocketAgent.xcodeproj/) | Main iOS app and Xcode project |
| [PocketAgentActivity/](PocketAgentActivity/) · [PocketNativeActivity/](PocketNativeActivity/) · [PocketControlTunnel/](PocketControlTunnel/) | Activity and device-control components |
| [Sources/](Sources/) · [Tests/](Tests/) · [Shared/](Shared/) | Core library, tests, and shared code |
| [Scripts/](Scripts/) · [DeveloperTools/](DeveloperTools/) · [CI/](CI/) | Development tools, build scripts, and CI |
| [design/](design/) | Visual references and standalone design studies |
| [docs/new-design/](docs/new-design/) | New design: slides, videos, and screens |
| [docs/](docs/) | Development guidance, research, and AppFusion materials |

## Build and preview status

This is Jack and Lalith’s Tapp iOS repository. The hosted backend is maintained separately in a private repository. Main retains the internal project name **PocketAgent**. Open `PocketAgent.xcodeproj` with the `PocketAgent` scheme; run core tests with `swift test` from the repository root. See the [development guide](docs/DEVELOPMENT.md) for setup and dependencies.

The downloadable [AppFusion simulator preview](https://github.com/LALITH-GAUTAM/appfusion-hackathon/releases/tag/tapp-appfusion-preview) comes from the separate `appfusion-preview` branch, which uses `Tapp.xcodeproj`. Its branch, release, and verification history are documented in the [AppFusion collection](docs/appfusion/README.md#preview-and-source-branches). Live AI requires a privately supplied access code.

[Development notes](DEVELOPMENT_NOTES.md) and the [roadmap](ROADMAP.md) preserve engineering history. They include experiments and do not establish current device acceptance or App Store readiness.
