# Workflow

How work moves from an idea to `main` in Guldr, and what "done" means.

## Local setup

```bash
git clone https://github.com/MauroArguDev/Guldr.git
cd Guldr
git config core.hooksPath .githooks
open Guldr.xcodeproj
```

The hooks in `.githooks/` reject commits on `main` and pushes to `main`. They are the local half of the branch protection; the GitHub ruleset is the remote half.

## Language

Everything in the repository is written in English: code, identifiers, comments, documentation, ADRs, commit messages, pull requests, error and alert strings, and logs. User-facing text is written in English in code and translated to Spanish in the String Catalog; no other file contains Spanish.

Text in previews, the design system gallery and other debug-only code uses `Text(verbatim:)` (and `Button { … } label: { Text(verbatim: …) }`). A plain string literal is a localization key, so Xcode would add it to the String Catalog and it would wait for a translation that never ships.

When checking a change for Spanish, scan for common Spanish words (`de`, `para`, `tu`, `mes`…) as well as accented characters: Spanish without accents is easy to miss.

## Branches

`main` is always buildable and is never committed to directly. Every change starts on a short-lived branch named `type/short-description`:

| Type | Use |
|---|---|
| `feat` | New user-facing behavior |
| `fix` | Bug fix |
| `refactor` | Code change with no behavior change |
| `test` | Tests only |
| `docs` | Documentation only |
| `style` | Formatting, lint fixes |
| `chore` | Project configuration, tooling, dependencies |
| `ci` | GitHub Actions |

Examples: `feat/budget-ring`, `fix/widget-refresh`, `chore/swiftlint`.

## Commits

- [Conventional Commits](https://www.conventionalcommits.org/), in English, imperative mood, lowercase: `feat: add monthly budget ring`.
- One line of 75 characters or fewer, saying specifically what changed. No body and no trailers, including `Co-Authored-By`.
- Small commits: one logical step each, easy to review on its own. A commit should build on its own.
- The *why*, when it isn't obvious from the diff, goes in the pull request description.

## Pull requests

1. Push the branch and open a PR against `main`. The template asks for what, why, how to test, light/dark screenshots and the checklist below.
2. CI must be green (see [Continuous integration](#continuous-integration)).
3. Merge with `gh pr merge --rebase --delete-branch`. Only rebase merging is enabled, so history stays linear.
4. `git switch main && git pull`.

## Testing

- **Framework:** Swift Testing (`@Test`, `#expect`). The project has no UI test target: UI is verified with light/dark previews and on device (see the Definition of Done), which keeps CI fast.
- **Where tests live** ([ADR 006](decisions/006-guldr-core-package.md)):

  | Suite | Runs with | Contains |
  |---|---|---|
  | `Packages/GuldrCore/Tests/GuldrCoreTests` | `swift test` on macOS, no simulator, seconds | Almost everything: money, dates, models, persistence, calculations, preview data |
  | `GuldrTests` | `xcodebuild test` on a simulator, hosted in the app | Only what needs the app bundle or app-target code: `AppGroupID` in Info.plist, the store loader, motion rules |

- **Persistence:** tests never touch the real store. Use `PersistenceController(mode: .inMemory)`, which builds the versioned schema and seeds the default categories, or, for App Group behavior, a temporary folder injected as the group container (see `PersistenceControllerTests`).
- **Mockup numbers:** `PreviewData` reproduces the mockups' amounts, and its tests check every total, so calculations are verified against the same numbers the screens are compared with.

- **Priorities:**

  | Area | What to cover | Priority |
  |---|---|---|
  | Financial calculations | Balance, monthly income and expenses, budget usage, over-budget | High |
  | ViewModels | Validation, save paths, edge cases (zero, negative, very large amounts) | High |
  | Formatting | Currency and dates in English and Spanish | Medium |
  | Services | Biometrics, notifications and export behind protocols, tested with fakes | Medium |
  | Views | Previews build in light and dark | Low |

- **Goal:** every logic change comes with tests; aim for 60%+ coverage of ViewModels and services.
- **Run:**

  ```bash
  swift test --package-path Packages/GuldrCore
  xcodebuild test -project Guldr.xcodeproj -scheme Guldr -only-testing:GuldrTests \
    -destination "platform=iOS Simulator,name=iPhone 17,OS=latest"
  ```

## Continuous integration

The `test` job starts the simulator's cold boot with the [`prepare-simulator`](../.github/actions/prepare-simulator/action.yml) action, which selects a pinned Xcode and boots the device in the background, and compiles the app meanwhile: `build-for-testing` targets any simulator, so it does not need the device. Before testing, [`wait-for-simulator`](../.github/actions/wait-for-simulator/action.yml) waits for the boot to finish and until `xcodebuild` lists the simulator as a destination. On a cold runner the simulator can report as booted before `xcodebuild` sees it; the wait (up to 30 attempts, about 10 minutes; ~6 minutes observed) and `-destination-timeout 120` absorb that race.

### `CI` — required on every pull request

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on pull requests against `main`, on pushes to `main` and on demand.

| Job | Runner | What it does |
|---|---|---|
| `changes` | `ubuntu-latest` | Lists the files the PR changes. If they are only Markdown or under `docs/`, the macOS jobs are skipped. |
| `core-tests` | `macos-26`, Xcode 26.6 | Runs `swift test` for `GuldrCore` with no simulator and fails if zero tests ran, then SwiftLint in strict mode over the whole repository with the binary the package pins, so any warning fails, then builds the Release configuration (no tests, no signing) so code that only compiles in Debug, such as previews using `#if DEBUG` helpers, fails in CI. Timeout: 20 minutes. |
| `test` | `macos-26`, Xcode 26.6 | Boots the iPhone 17 simulator while it runs `build-for-testing`, then `test-without-building` for `GuldrTests`, and fails if zero tests ran. Timeout: 25 minutes. On failure it uploads the `.xcresult` bundle as an artifact for 7 days. |

- **Required:** the `main` ruleset blocks merging until `test` and `core-tests` succeed. Jobs skipped for a docs-only PR report success, so documentation changes are not blocked.
- **Pushes to `main` always run both jobs**, whatever changed.
- **Concurrency:** a new push to a PR cancels its run in progress; runs on `main` always finish.
- **Speed:** the Release build runs in `core-tests`, in parallel with `test`, which is the longer job. Both builds compile arm64 only; a generic simulator destination would also compile x86_64. Code coverage, indexing and parallel simulator clones are disabled in CI.
- **Package cache:** Swift packages are resolved into `SourcePackages/` (gitignored) and cached with a key built from the Xcode version and both `Package.resolved` files. Only runs on `main` save the cache; pull requests restore it but never write it, so a PR can't change what another run gets.
- **Security:** the workflow token is read-only (`contents: read`), checkout does not persist credentials, third-party actions are pinned to a commit SHA, pull requests only read the package cache, and [Dependabot](../.github/dependabot.yml) proposes weekly updates for them.

### Reproduce CI locally

```bash
UDID=$(xcrun simctl list devices available -j \
  | jq -r '[.devices[][] | select(.name == "iPhone 17")] | last | .udid')
xcrun simctl bootstatus "$UDID" -b

xcodebuild build-for-testing -project Guldr.xcodeproj -scheme Guldr \
  -destination "id=$UDID" -only-testing:GuldrTests -derivedDataPath DerivedData \
  -enableCodeCoverage NO COMPILER_INDEX_STORE_ENABLE=NO CODE_SIGNING_ALLOWED=NO

xcodebuild test-without-building -project Guldr.xcodeproj -scheme Guldr \
  -destination "id=$UDID" -only-testing:GuldrTests -derivedDataPath DerivedData \
  -enableCodeCoverage NO -parallel-testing-enabled NO
```

### When Xcode changes

- The pinned version lives in `XCODE_VERSION` in the workflow and must exist on the `macos-26` runner image. Bump it when GitHub ships a newer Xcode.
- The project file must stay in a format the CI Xcode can open (currently `objectVersion = 77`). In Xcode, keep **Minimize Project References** and **Strictly Validate** unchecked in the project's File Inspector.

## Linting

[SwiftLint](https://github.com/realm/SwiftLint) runs on every build through the `SwiftLintBuildToolPlugin` from [SwiftLintPlugins](https://github.com/SimplyDanny/SwiftLintPlugins), attached to the `Guldr`, `GuldrWidgetExtension` and `GuldrTests` targets and to both `GuldrCore` targets. The version is pinned in `Package.resolved`, so Xcode, every developer and CI use the same one. CI runs it in strict mode in the `core-tests` job.

- Rules live in [`.swiftlint.yml`](../.swiftlint.yml): the default rules plus a few opt-ins (`empty_count`, `first_where`, `toggle_bool`…), lines up to 140 characters (error at 200). `Packages/GuldrCore/.swiftlint.yml` inherits it with `parent_config`, because Xcode runs the package's plugin from the package folder, where the root file is not found.
- Two custom rules enforce [DESIGN.md › Motion](design/DESIGN.md#motion): `raw_animation` flags `withAnimation` and `.animation(` and `raw_haptic` flags literal `.sensoryFeedback(.…)` outside `Motion.swift`. Animate with `withMotion(_:_:)`, `.motion(_:value:)` or `.motionTransition(_:)`, and use `Haptics` tokens.
- **Zero warnings** is the bar: a pull request does not add SwiftLint warnings.
- The first build after cloning asks to **Trust & Enable** the plugin in Xcode. CI skips that prompt with `-skipPackagePluginValidation`.
- Disable a rule inline only with a comment explaining why: `// swiftlint:disable:next rule_name — reason`.

## Definition of Done

### Feature

- [ ] Builds without warnings
- [ ] Logic covered by tests
- [ ] Uses design-system tokens only (no hard-coded colors, sizes or radii)
- [ ] Handles empty, loading and error states
- [ ] No hard-coded user-facing strings; English and Spanish in the String Catalog
- [ ] Interactive elements have accessibility labels; decorative ones are hidden from VoiceOver

### Screen

- [ ] Everything in *Feature*
- [ ] Matches its mockup in `docs/design/mockups/`
- [ ] Light and dark previews
- [ ] Correct layout on the smallest (iPhone SE) and largest (Pro Max) screens
- [ ] Correct layout at the largest accessibility Dynamic Type size
- [ ] Usable end to end with VoiceOver
- [ ] Checked in English and Spanish with no truncated strings
- [ ] Animations and haptics follow [DESIGN.md › Motion](design/DESIGN.md#motion) and were checked with Reduce Motion on and off

### Release

- [ ] Every v1.0 item in the [roadmap](ROADMAP.md) is checked
- [ ] No crashes in a 10-minute session on a real device
- [ ] Privacy manifest up to date
- [ ] README with screenshots and demo GIF
- [ ] Version tagged on `main`

## Versioning

Both numbers live in [`Config/Shared.xcconfig`](../Config/Shared.xcconfig), shared by the app and the widget, which App Store Connect requires to match.

| Setting | Shown as | Rule |
|---|---|---|
| `MARKETING_VERSION` | Version, `1.0.0` | [Semantic versioning](https://semver.org): patch for fixes, minor for features, major for breaking changes. Raised once per release, in that release's PR. |
| `CURRENT_PROJECT_VERSION` | Build, `1` | A whole number raised by one for every upload to App Store Connect, never reused, never reset when the version changes (author's call, 2026-10-23). |

Before every archive that will be uploaded:
1. On a branch such as `chore/build-4`, raise `CURRENT_PROJECT_VERSION` by one.
2. Merge its PR, then archive from `main`, so every build in TestFlight matches a commit on `main`.

Xcode's **Manage Version and Build Number** option in **Distribute App** stays off, so the repository always holds the uploaded number. After the App Store release, `main` is tagged `v1.0.0`.

## Public pages

The privacy policy and the support page, which App Store Connect and Settings › About link to, are served by GitHub Pages from the `gh-pages` branch:

| Page | URL | Source on `main` |
|---|---|---|
| Privacy policy | https://mauroargudev.github.io/Guldr/privacy/ | [`docs/PRIVACY.md`](PRIVACY.md) |
| Support | https://mauroargudev.github.io/Guldr/support/ | [`docs/SUPPORT.md`](SUPPORT.md) |

`gh-pages` holds only these pages, a landing page and the layout, so the rest of `docs/` isn't published as a site. To change a page:
1. Edit it in `docs/` through a normal PR.
2. Once it's merged, check out `gh-pages` in a separate worktree (`git worktree add ../guldr-pages gh-pages`).
3. Run `scripts/publish-pages.sh ../guldr-pages`, then commit and push there. Pages rebuilds in about a minute.

A change to the privacy policy also updates its **Effective** date.

## Architecture decisions

Non-obvious decisions are recorded as ADRs in [`decisions/`](decisions/), using [`000-template.md`](decisions/000-template.md).

- Write one when a choice constrains future work, has real alternatives, or would make someone ask "why is it like this?".
- Number them sequentially (`005-…`) and add them to the [index](decisions/README.md).
- ADRs are not edited after they are accepted; a new ADR supersedes the old one.

## Working with Claude Code

Claude Code is a pair programmer on this project, guided by [`CLAUDE.md`](../CLAUDE.md).

| Practice | Why |
|---|---|
| One file or one logical step per request | Keeps context small and output precise |
| Describe inputs, outputs and constraints | "Receives X, shows Y, uses token Z" beats "build the budget screen" |
| Build after every step | Never pile up unverified files |
| Generate first, refactor in a separate step | Smaller, reviewable diffs |
| Ask for the reasoning behind non-trivial code | Every line must be defensible in a code review |

What stays with the author: architecture and UX decisions, Xcode configuration (targets, signing, capabilities), visual review of previews, and App Store Connect.
