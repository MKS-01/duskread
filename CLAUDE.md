# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

DuskRead — a Kotlin Multiplatform reading app: save a link, follow a blog's
RSS feed, and hear posts read back as audio, with a focus timer around it all.
Used mostly on an Android phone, one-handed, so everything sits in the lower
third of the screen.

**Two UIs.** Android draws with Compose Multiplatform from
`composeApp/src/commonMain/kotlin/dev/mks/duskread/ui/`. **iOS draws with
SwiftUI**, in `iosApp/iosApp/`, over the same Kotlin through
`composeApp/src/iosMain/.../bridge/`. Both read the same design values from
`ui/theme/DesignTokens.kt` and `ui/theme/IconPaths.kt` — never hard-code a
colour, radius, duration or glyph on either side.

**Where a platform does something Kotlin cannot, write it natively.** Kotlin
keeps the *port* — the interface, and the types either side agree on — and the
platform supplies the adapter. `KeyValueStore` and `SecretStore` are
implemented in Swift (`iosApp/iosApp/Storage/`) so the token can live in the
Keychain; `Speaker` is implemented in Kotlin/Native over `AVSpeechSynthesizer`
because the shared `Flow<SpeechProgress>` contract is worth keeping. Which
side an adapter lands on is a judgement per case — the rule is that the
*contract* stays in `commonMain`, so neither platform invents its own shape
for the same job.

The four things the app does, and where each lives:

- **Saved links** — `links/` (`LinkLibrary`, `SavedLink`, `LinkMetadata`:
  a pasted or shared URL is usable immediately and backfills its real title)
- **Feeds** — `links/` (`Feed`, `FeedLibrary`, `FeedSync`, `FeedPostCache`)
- **Readback** — two halves. `speech/` (`Speaker`) is the phone reading an
  article aloud with its own TTS, which is what everyone gets. `reader/`
  (`Reader`, `AudioPlayer`) browses the WAV library the separate
  [readback](https://github.com/MKS-01/readback) project generates; that
  integration is **read-only** — the app reads what a sync step puts on the
  device and never writes to `library.db` — and its tab is **hidden unless
  switched on** by tapping the version line in Settings three times, because
  the sync script that fills it is one person's.
- **Focus timer** — `pomodoro/`

**Notion is optional.** The app has to be complete without it: setup is one
pasted token, the app finds or creates its own databases
(`notion/NotionProvision.kt`), and no screen may require a connection.

**This is a personal learning and exploration project.** Trying an unfamiliar
API, library or tool is in scope and does not need justifying.

`README.md` describes how the app is put together — do not restate it here.
The landing page used to live in this repo at `docs/design-system/` (a
three-act visual-language reference: Concept, Walkthrough, How it works,
plus a token table) and deploy to GitHub Pages. As of September 2026 that
page moved to the `mksbrew` monorepo, served from there at
https://mksbrew.dev/hacks/duskread/ — **this repo no longer carries the landing
page source, its deploy workflow, or the tokens reference.** Edit the page
in `mksbrew`, not here. Its structure has since changed there (rewritten
as a product pitch page the same month) and can drift from what this repo
describes; don't treat the description above as current — read the page,
or `mksbrew`'s own `CLAUDE.md`, instead. See `duskread-feature-rollout`
for keeping it in step with a shipped change.
`docs/architecture.md` remains the single design document in this repo: how
the pieces connect, the Notion schema, on-device storage, the sync trigger,
canonical URLs, authentication and offline behaviour. It carries only what
is built, not invariants, descoped decisions or per-flow diagrams; `git log`
keeps the rest.

## Build and verify

```bash
./gradlew :androidApp:installDebug        # the normal loop, ~5s warm
./gradlew :composeApp:compileAndroidMain  # fast sanity check that common code compiles
```

**Do not build iOS unless asked** — a cold Kotlin/Native build is over ten
minutes. Do build iOS when the change touches `iosMain/` or `iosApp/`; that
is the target it ships on.

Gradle task names differ from a normal Android project because `composeApp`
uses the AGP 9 `androidLibrary` KMP DSL, not `com.android.library`:

- `:composeApp:compileAndroidMain` — **not** `compileDebugKotlinAndroid`, which
  does not exist and will fail with "task not found"
- `:androidApp:compileDebugSources`, `:composeApp:compileKotlinIosSimulatorArm64`

Compiling proves nothing about layout. For any UI change, check it on a device:

```bash
adb shell am force-stop dev.mks.duskread
adb shell am start -n dev.mks.duskread/dev.mks.duskread.android.MainActivity
adb exec-out screencap -p > /tmp/check.png
```

Emulators available via `~/Library/Android/sdk/emulator/emulator -list-avds`.

### Running on iOS

There is no Gradle run task — Compose Multiplatform only builds a framework
for iOS, so it needs the Xcode host app in `iosApp/`. That project is
generated by [XcodeGen](https://github.com/yonaskolb/XcodeGen) from
`iosApp/project.yml` and gitignored, not committed, so regenerate it first:

```bash
cd iosApp && xcodegen generate && cd ..

xcodebuild -project iosApp/iosApp.xcodeproj -scheme iosApp \
  -destination 'platform=iOS Simulator,name=iPhone 17' -configuration Debug build

xcrun simctl boot "iPhone 17" 2>/dev/null; open -a Simulator
APP_PATH=$(find ~/Library/Developer/Xcode/DerivedData/iosApp-*/Build/Products/Debug-iphonesimulator \
  -maxdepth 1 -name "DuskRead.app")
xcrun simctl install "iPhone 17" "$APP_PATH"
xcrun simctl launch "iPhone 17" dev.mks.duskread
xcrun simctl io "iPhone 17" screenshot /tmp/ios_check.png
```

The product is `DuskRead.app`, not `iosApp.app` — the scheme is still
`iosApp`, but `PRODUCT_NAME` is the app's real name so that `CFBundleName` is
what the Settings app and permission prompts say. Deployment target is iOS 18
(`@Observable`, `onScrollGeometryChange`).

**Adding a Swift file needs `xcodegen generate` before it builds** — the Xcode
project is generated from `project.yml` and gitignored, so a file dropped into
`iosApp/iosApp/` is invisible until the project is regenerated. A "cannot find
X in scope" error for something you just wrote is almost always this.

Editing a Swift file only is a plain `xcodebuild`; editing Kotlin means the
pre-build script recompiles the framework first.

The `xcodebuild` step itself shells back out to Gradle via a pre-build
script (`:composeApp:embedAndSignAppleFrameworkForXcode`) — Xcode only links
the framework Gradle produces, it does not compile Kotlin. First build after
a clean is the ten-minutes-plus cold Kotlin/Native compile mentioned above;
after that it's incremental.

## Lint

```bash
./gradlew ktlintCheck    # all modules and source sets
./gradlew ktlintFormat   # auto-fix
```

Several rules are switched off in `.editorconfig` because they fight
deliberate layout — argument-list wrapping (related arguments are grouped
per line), multiline if/else bracing, blank lines between
when-conditions, filename-matches-declaration, and property naming. **Do not
re-enable them to "fix" a violation**; if lint objects to hand-tuned
formatting, the rule is wrong, not the code. Two PascalCase factories carry
`@Suppress("ktlint:standard:function-naming")` for the same reason.

## No tests

There are none. `commonTest` declares `kotlin("test")` but has no sources; the
aggregate task would be `:composeApp:allTests`. Do not invent test commands.

## Conventions that differ from Kotlin defaults

- **KDoc says why, not what, in two lines or fewer.** Every file and public
  type carries a short comment on why it exists or why it is shaped that way,
  never a restatement of the signature. Inline `//` comments justify a choice
  or flag a hazard, same limit. No exceptions for a tricky bug or tradeoff —
  the detail that does not fit goes in the commit message or, if it is a
  standing decision, `docs/architecture.md`, not a longer comment.
- **British spelling in prose and comments** (colour, behaviour, amortised,
  normalised); identifiers stay American (`color`, `AudioPlayer`).
- **Private file-level constants are PascalCase**, not `SCREAMING_SNAKE_CASE`:
  `private const val MotionMs = 320`, `private val TwoPaneBreakpoint = 720.dp`.
- Imports are always explicit; no wildcards, even for long Compose blocks.
- Comments hard-wrap around 80–90 chars; content prose strings do not wrap.

## Icons

Use `ui/theme/DuskReadIcons.kt`, not `Icons.Filled.*` — the set is stroked to match
the type weight, and mixing in a filled Material glyph is immediately visible.

The shapes live in `ui/theme/IconPaths.kt` as SVG path data, because SwiftUI
parses the same strings — `DuskReadIcons` only builds `ImageVector`s from
them. **Add a new glyph there**, not as a `PathBuilder` block, or iOS will not
have it. Don't reach for SF Symbols on the Swift side either: the set is drawn
from one construction rule at one stroke weight, and a system glyph beside it
is immediately visible.

## Colour and design tokens

All colour comes from `MaterialTheme.colorScheme`, defined in
`ui/theme/Theme.kt` — which now builds itself from `DesignTokens`, where the
values actually live so Swift can read them too. There are two schemes and
the app swaps between them at runtime: **Paper Black** (near-black ground,
warm-white ink, a single terracotta accent) and **Ink**, the same layout with
the hue drained out — lightness, weight and spacing are the only things left
to separate elements. So never hard-code a `Color(0x…)` in a screen: a
literal survives the swap to Ink and immediately looks wrong.

Sizes that carry a decision — reading gutters, corner radii, the bar
clearance — live in `ui/theme/Tokens.kt`, which is the `Dp` face of
`DesignTokens`. Add a value to `DesignTokens` and expose it through `Tokens`,
not the other way round. Optical one-off nudges stay inline; naming one
implies a system that is not there.

A token expressed as a distance from *system* furniture does not port by its
number: Android's gesture inset is a few dp where iPhone's home-indicator safe
area is about 34pt, so `BarInset` is measured from the physical bottom edge
on both — on Android a larger nav-bar inset wins, on iOS the bar sits inside
the safe area, clear of the home indicator. Pure values — radii,
stroke, gaps, durations — port as they are.

## The skills in `.claude/skills/`

### Motion and design

Seven skills from [emilkowalski/skill](https://github.com/emilkowalski/skill)
(MIT, vendored rather than installed via `npx skills add`, so only the ones
that apply here are present): `apple-design`, `animate` (+ `RECIPES.md`),
`animation-vocabulary`, `find-animation-opportunities`, `improve-animations`,
`review-animations` and `emil-design-eng`.

**They are written for the web** — CSS, Pointer Events, Motion. They applied
directly to the landing page's easing tokens, scroll reveal, segmented
switch and reduced-motion block, but that page now lives in `mksbrew`, not
here. For `composeApp/` only the
*reasoning* transfers — the gate (should this animate at all), the named
purpose, ease-out for entrances, sub-300ms for UI — and it lands on
`animateDpAsState`, `spring()` and `tween()` in `ui/theme/Tokens.kt`'s
`Motion` object, never on a `cubic-bezier` string.

`review-animations` is `disable-model-invocation: true`; invoke it yourself
with `/review-animations`.

### This project

`duskread-design-system` for UI work on either side, `duskread-readme` for
`README.md` (what belongs there versus in `docs/architecture.md`, the fixed
section order, the facts to re-derive from `libs.versions.toml`),
`duskread-setup` for standing the app up from a fresh clone (the two Notion
databases and their exact property names, the PAT, readback's folder
grant), `duskread-code-docs` for comments and KDoc (why not what, and when a
decision outgrows a comment and belongs in `docs/architecture.md`),
`duskread-feature-rollout` for propagating a shipped feature to
`docs/architecture.md`, `README.md` and the `mksbrew` landing page without
missing one, plus `duskread-verify` and `duskread-crash-audit`.

### Android

Only `edge-to-edge`, `adaptive` and `testing-setup` are kept — the rest of
the stock Android skill set was pruned because it targets native Android apps
and did not apply here. **`edge-to-edge` and `adaptive` are still written for
native Android apps; this is Compose Multiplatform.** Anything Android-only
they suggest — Compose MediaQuery, Android instrumentation tests — can only
live in `androidMain` or `androidApp`, never `commonMain`.

State is plain snapshot state hoisted into `App.kt`, but behind
`data/Observed.kt` so each holder is a `StateFlow` as well — one setter writes
both, so Compose recomposes as before and the iOS bridge can subscribe.
Libraries are constructed by `data/AppGraph.kt` and reached through
`LocalAppGraph`; the `rememberX()` factories are one-liners over it now. Still
no ViewModel, no DI framework, no navigation library. Keep it that way unless
asked.

On the Swift side, state is `@Observable` stores in `iosApp/iosApp/Bridge/`,
each holding a `Cancellable` per subscription — cancel it on `deinit`, or the
collector outlives the view and keeps the graph alive.

## Commits

Sentence-case imperative subject, no `feat:`/`fix:` prefixes or scopes.
