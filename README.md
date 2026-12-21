<p align="center">
  <img src="docs/new-design/wordmark.png" alt="Tapp.ai" width="420">
</p>

<p align="center"><strong>Tell it what you need.</strong><br>Tapp moves through your iPhone apps while you watch.</p>

<p align="center">
  <a href="docs/new-design/README.md">See the app now</a> ·
  <a href="docs/new-design/slides/Tapp-Now.pptx">View the slides</a> ·
  <a href="docs/new-design/videos/Walkthrough.mp4">Watch the walkthrough</a> ·
  <a href="docs/DEVELOPMENT.md">Build Tapp</a>
</p>

<p align="center"><img src="docs/new-design/walkthrough.gif" alt="Tapp walkthrough: hello, plan, move, talk" width="900"></p>

## Where Tapp is now

Tapp plans a task, then moves through your other apps for you, checking each step on screen before the next one. It asks before anything is paid, sent or deleted, and you can stop it at any time by tapping the Island or saying “stop”.

<table>
  <tr><th width="20%">Hello</th><th width="20%">Plan</th><th width="20%">Move</th><th width="20%">Talk</th><th width="20%">History</th></tr>
  <tr>
    <td><img src="docs/new-design/screens/hello.png" alt="Hi. I'm Tapp."></td>
    <td><img src="docs/new-design/screens/plan.png" alt="Planning a Spotify task"></td>
    <td><img src="docs/new-design/running.gif" alt="Now running: each step checked on screen"></td>
    <td><img src="docs/new-design/screens/listening.png" alt="Listening"></td>
    <td><img src="docs/new-design/screens/history.png" alt="Past tasks"></td>
  </tr>
</table>

*Recorded from the current app in the iOS Simulator with its built-in demo data. Slides, videos and more screens are in [docs/new-design](docs/new-design/README.md).*

## Earlier: AppFusion (November 2026)

The first version, shown at AppFusion, took a spoken request, opened Spotify, entered “Daft Punk,” and checked the search results: [demo video](docs/appfusion/materials/tapp/demo-footage/Tapp-In-Action-Refined-Split.mp4) · [pitch deck](docs/appfusion/materials/tapp/Tapp-AppFusion.pptx).

## Start exploring

| If you want to… | Start here |
| --- | --- |
| See the app now | [Slides, videos, and screens](docs/new-design/README.md) |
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
| [docs/new-design/](docs/new-design/) | The app now: slides, videos, and screens |
| [docs/](docs/) | Development guidance, research, and AppFusion materials |

## Build and preview status

This is Jack and Lalith’s Tapp iOS repository. The hosted backend is maintained separately in a private repository. Main retains the internal project name **PocketAgent**. Open `PocketAgent.xcodeproj` with the `PocketAgent` scheme; run core tests with `swift test` from the repository root. See the [development guide](docs/DEVELOPMENT.md) for setup and dependencies.

The downloadable [AppFusion simulator preview](https://github.com/LALITH-GAUTAM/appfusion-hackathon/releases/tag/tapp-appfusion-preview) comes from the separate `appfusion-preview` branch, which uses `Tapp.xcodeproj`. Its branch, release, and verification history are documented in the [AppFusion collection](docs/appfusion/README.md#preview-and-source-branches). Live AI requires a privately supplied access code.

[Development notes](DEVELOPMENT_NOTES.md) and the [roadmap](ROADMAP.md) preserve engineering history. They include experiments and do not establish current device acceptance or App Store readiness.
