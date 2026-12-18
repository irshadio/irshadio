### Hi, I'm Irshad

I build the layers under mobile apps: languages, UI frameworks and developer tools. Most of my work aims at one thing — native apps that are small, fast to start and pleasant to write, without a VM or a JavaScript bridge in between.

Right now I'm building **[Vex](https://vexlang.org)**, a compiled language, and **[Vex UI](https://ui.vexlang.org)**, a framework that draws real UIKit and Android views from one codebase.

<br>

<p align="center">
<a href="https://github.com/vex-language/vex-lang"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-lockup-dark.svg"><img src="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-lockup-light.svg" alt="Vex" height="40"></picture></a>
<img src="assets/divider.svg" alt="" height="40">
<a href="https://github.com/vex-language/vex-ui"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-ui-lockup-dark.svg"><img src="https://raw.githubusercontent.com/vex-language/.github/main/assets/vex-ui-lockup-light.svg" alt="Vex UI" height="56"></picture></a>
</p>

#### [vex-language](https://github.com/vex-language) — creator and maintainer

| Project | What it is | Built with |
|---|---|---|
| [vex-lang](https://github.com/vex-language/vex-lang) | Compiled, statically typed language. Compiles ahead of time through C to a standalone native binary; a hello world is about 50 KB and starts in under 2 ms. Tracing GC, type inference, optionals, exhaustive matching. | Go, C |
| [vex-ui](https://github.com/vex-language/vex-ui) | Native UI framework for iOS and Android. Views are plain Vex; state changes rebuild the tree, diff it, and patch only the native views that changed. One flex layout engine for both platforms. | Vex, C, Objective-C, Kotlin |

#### Tools

| Project | What it is | Built with |
|---|---|---|
| [figmcp](https://github.com/irshadio/figmcp) | Local MCP server that turns Figma frames into Flutter and React code, and lets coding agents design in Figma. Reads the open file through a plugin, so no API calls and no rate limits. [figmcp.web.app](https://figmcp.web.app) | Node.js, Figma Plugin API |
| [mvvm](https://github.com/irshadio/mvvm) | Reference MVVM architecture for Flutter: Riverpod, Freezed, fpdart, flavors, one fixed set of patterns for adding features. | Dart, Flutter |

<br>

#### Open source contributions

| Project | Contribution | Status |
|---|---|---|
| [flutter/flutter](https://github.com/flutter/flutter) | [iOS a11y: don't crash when a scrollable reports an infinite scroll position](https://github.com/flutter/flutter/pull/196516) | Merged |
| [flutter/flutter](https://github.com/flutter/flutter) | [iOS a11y: place accessibility scroll views in the FlutterView's coordinate space](https://github.com/flutter/flutter/pull/198967) | In review |
| [flutter/flutter](https://github.com/flutter/flutter) | [iOS: round viewport metrics to whole physical pixels](https://github.com/flutter/flutter/pull/196771) | In review |

[All my Flutter PRs →](https://github.com/flutter/flutter/pulls?q=is%3Apr+author%3Airshadio)

<br>

#### How I work

- **Speed is a feature.** Runtime and allocator changes are benchmarked against an equivalent Go or C program before they ship.
- **Design before code.** Language and framework changes start as a written design with the trade-offs on the page.
- **Small, reviewable changes.** One logical change per commit, CI on every PR, docs that are checked like code.
- **Boring interfaces.** No special-case keywords when a general feature will do: Vex UI is ordinary Vex, built on interfaces, generics and builder blocks.

#### Stack

Go · C · Dart / Flutter · Swift / Objective-C · Kotlin · TypeScript — compilers, runtimes, mobile platforms, developer tooling.

<br>

<sub>[hello@vexlang.org](mailto:hello@vexlang.org) · [vexlang.org](https://vexlang.org) · [ui.vexlang.org](https://ui.vexlang.org) · [figmcp.web.app](https://figmcp.web.app)</sub>
