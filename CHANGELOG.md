# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.6.4] - 2026-12-31

### Security

- **Cleared 13 advisories in the development tools**, two of them critical, in
  Vite, Vitest, ESLint and packages they pull in. Several allowed command
  execution on Windows machines running the dev server or build. None of the
  affected packages ship to the site, whose runtime dependencies are unchanged.
- The minimum Vitest version is now 5.1.2. Vitest and its coverage plugin each
  require the exact same version of the other, so `npm audit fix` and
  `npm update` could not move them; they have to be installed together.

## [1.6.3] - 2026-09-27

### Changed

- **The data refresh checks daily instead of on Mondays.** WHO publishes weekly
  but not on a fixed day, and a Monday-only check added up to four days to its
  own delay: the update WHO posted at 11:59 UTC on Thursday 24 September waited
  until the following Monday. It now runs at 14:17 UTC, so a late-morning
  update is live the same day. A day with nothing new commits and deploys
  nothing, as before.

### Added

- MIT license. Until now the public repository had none, which legally meant
  all rights reserved.

## [1.6.2] - 2026-09-27

### Fixed

- **Five country names showed a "�"**: Türkiye, Réunion, Côte d'Ivoire, Curaçao
  and Saint Barthélemy. The damage is in WHO's own file, which holds the bytes
  for the replacement character itself where the accented letter belongs, so
  nothing downstream could decode it back. The data build repairs these names,
  keyed on the exact damaged spelling so a fix upstream passes through
  untouched, and reports any newly damaged name as a warning on the refresh
  run instead of shipping it silently.

## [1.6.1] - 2026-09-27

### Fixed

- **The browser tab still showed the React logo** from the original
  create-react-app template, as did the home-screen and install icons. The
  tracker now has its own icon, drawn once as an SVG from which the PNG and ICO
  sizes are rendered.
- **The two columns ended at different heights.** The map was a fixed 500px,
  so on every desktop width it stopped 140–160px above the panel beside it,
  leaving an empty band under the map. It now fills its column, and Leaflet is
  told when its container resizes, since it measures only once and would
  otherwise leave grey, untiled strips.
- **Two colour systems side by side.** MUI used its own defaults, so in dark
  mode the cards and the right-hand panel were a neutral grey while the map
  frame and the table were the design tokens' blue-grey, with different corner
  radii and shadows. MUI's theme now takes its surfaces, text colours and radius
  from the tokens, and a test keeps the two in step. This also makes the WCAG
  contrast check on the metric colours true of the page: it measured them
  against the token surface, which the cards had not been using.
- The README screenshot showed the old layout and figures.

## [1.6.0] - 2026-09-27

### Added

- **Date filter.** Show all time, the last 4 weeks, 3 months, 6 months or year,
  or any custom run of WHO reporting weeks. The cards, table, map and chart all
  follow it: cases and deaths become the totals reported in the period, and new
  cases those of its final week. Custom ranges pick from the actual reporting
  weeks, so nothing is rounded behind the user's back.
- **The period is kept in the URL**, so a filtered view survives a reload and can
  be bookmarked or shared. Presets are stored as relative periods
  (`?period=3m`), so a bookmarked "last 3 months" stays current as data arrives;
  custom ranges as explicit weeks (`?from=…&to=…`).
- **The chart follows the selected country** instead of always showing the
  world.
- `covid-history.json`, each country's weekly figures (about 15KB gzipped),
  requested alongside the snapshot so the first paint does not wait for it. The
  deploy refuses a build whose history and snapshot cover different weeks.

### Changed

- **Map circles are scaled to the largest value in view** rather than by fixed
  per-metric multipliers. Those were tuned for all-time totals, and drew a
  three-month period as dots too small to see.
- Figures under a thousand show as whole numbers: "830", not "830.0".

### Fixed

- **Map popups were unreadable in dark mode.** Leaflet paints them white, but
  the country name used the theme's text colour — light grey on white. Popups
  now use the theme's surface and text colours.
- Countries with nothing to show for the selected metric no longer draw a
  circle. A zero-radius circle still drew its outline, so a short period
  dotted the map with hundreds of points that each read as "cases here".
- The new-cases line in map popups was unstyled: the rule still targeted the
  removed "recovered" line.

## [1.5.1] - 2026-09-27

### Fixed

- **The worldwide totals understated WHO's own figures by 1.66 million cases.**
  Countries were kept only if the geometry source had coordinates for them,
  which silently dropped nine WHO territories — Puerto Rico and Kosovo among
  them — from the table, the picker and the global sums. The totals now cover
  every WHO country (779,395,136 cases, not 777,731,794) and match WHO; the
  nine are listed and selectable, just not drawn on the map. Selecting one
  keeps the world view, where the previous map code would have crashed on its
  missing coordinates.
- **Nothing stopped a broken upstream being published.** The refresh commits
  and deploys unattended, and its tests use fixtures, so an empty geometry
  response or a truncated CSV would have gone live as the week's figures. The
  data build now refuses a snapshot that is empty, goes back in time, or has
  lost more than five countries.
- **An older deploy could overwrite a newer one.** Every commit on `main`
  deploys itself, and deploys could run concurrently, so a slow CI deploy
  finishing after a data refresh put the previous week's figures back. Deploys
  now run one at a time and skip a commit that `main` has already moved past.
- **Failed browser tests left no evidence.** CI uploaded a Playwright report
  that was never written, because only the GitHub reporter ran. The HTML report,
  with traces and screenshots of any failure or retry, is now produced.
- The docs claimed "around 80 countries still report new cases". In a typical
  recent week it is fewer than 40; about 90 did over the past year.

### Security

- The deploy ran `firebase-tools@latest` with the service-account key in reach,
  so whatever version npm served that day received it. It is now pinned.
- `release.yml` pasted its manual `tag` input into a shell script. The input is
  now passed through the environment and validated as a version tag.
- `ci.yml` declares read-only repository permissions instead of inheriting the
  repository default, and the refresh's deploy job drops write access.

### Changed

- GitHub Actions moved to `checkout`, `setup-node` and `upload-artifact` v7.
  The v4 releases target Node 20, which Actions has deprecated and was
  force-running on Node 24 with a warning on every job.

## [1.5.0] - 2026-09-26

Three defects in the automation and hosting added in 1.4.0, each of which
reported success while doing the wrong thing.

### Fixed

- **The weekly refresh deployed the previous week's data.** The reusable deploy
  checked out the commit its calling run started from. The refresh pushes a new
  commit partway through, so every refresh deployed the snapshot from before it:
  the live site ran one week behind the repository with every job green. The
  refresh now passes the commit it pushed and the date it contains, and the
  deploy fails if the built snapshot does not match that date.
- **Every scheduled refresh committed and redeployed, whether or not WHO had
  published.** The snapshot records the date the fetch ran, so the file always
  differed. The comparison now ignores that field, and the file is left
  untouched when the figures are unchanged.
- **The page itself was still cached for an hour.** 1.4.0 set `no-cache` on
  `/index.html`, but Firebase matches header rules against the requested URL,
  not the rewrite target, so `/` and every other route kept the default
  `max-age=3600`. Each release deletes the previous hashed bundles, so a cached
  page could request scripts that no longer exist. The rule now covers every
  extensionless path.

### Changed

- `.gitignore` also covers `.env`, Firebase CLI debug logs and service-account
  key files, so none can be committed to this public repository by accident.
- README corrected where it had drifted: coverage, spec count and test runtime.

## [1.4.0] - 2026-08-31

Closes the last gap in the automation, plus an accessibility fix and hosting
corrections found by inspecting the deployed site rather than the repository.

### Added

- **Automated deploys.** The weekly WHO refresh committed to `main` but never
  reached the live site, so the repository updated itself while the published
  figures stayed frozen at whatever the last manual deploy contained. By the
  time this landed the site was seven days of data behind.

  A plain `on: push` trigger would not have fixed it: the refresh commits using
  `GITHUB_TOKEN`, and GitHub does not start workflows from pushes made with it,
  so the one case worth automating would never have fired. Deploy is therefore a
  reusable workflow with two callers — `ci.yml` once lint, types, unit tests, the
  browser suite and the audit have all passed on `main`, and `refresh-data.yml`
  when the refresh actually changed the figures.

  The deploy asserts the data snapshot is present and non-empty in the build
  before publishing, so a broken data step fails rather than replacing the live
  site with an app that has nothing to show. The service-account key is written
  outside the workspace and removed on exit.

### Fixed

- **No `main` landmark.** The page had a header and a section but nothing marked
  the primary content, so screen-reader landmark navigation and skip-to-content
  had no target at all.
- **Hosting cache headers were wrong in both directions.** Firebase served
  `max-age=3600` for everything. Asset filenames carry a content hash, so a
  changed file is a changed URL and they can be cached indefinitely; an hour
  meant re-fetching unchanged bundles. `index.html` is the opposite: at an hour a
  deploy stayed invisible until the previous copy expired. Assets are now
  immutable for a year, the entry point and the data snapshot revalidate.
- Added `X-Content-Type-Options`, `Referrer-Policy` and `X-Frame-Options`, none
  of which Firebase sets by default.

### Changed

- **Vitest 4 → 5**, which is faster than 4 was: the coverage run drops from about
  36s to 29s, recovering most of the regression 4 introduced.
- Dependencies refreshed to current within their existing ranges, including MUI
  9.4, ESLint 10.10 and Playwright 1.63. `npm audit` reports no vulnerabilities.

### Notes

- `pool: 'vmThreads'` was measured at roughly 30% faster again and deliberately
  not adopted: it runs specs inside `node:vm`, and this suite has already hit one
  module-identity problem with Leaflet under prebundling.
- The 15s `testTimeout` was re-checked rather than assumed. At the 5s default the
  suite still fails about one run in three under coverage, so the headroom
  remains earned.

## [1.3.0] - 2026-08-25

Every dependency brought current: seven majors, taken one at a time with the
suite green between each. `npm outdated` is now empty and the audit reports no
vulnerabilities.

### Changed

- **ESLint 9 → 10**, with `eslint-plugin-react-hooks` 5 → 7. The new plugin
  applies sixteen rules where the old one applied a handful; the code passes
  unchanged.
- **Vitest 3 → 4** and `@vitest/coverage-v8` 3 → 4.
- **Vite 7 → 8**, which bundles with Rolldown. Build time fell from about
  fifteen seconds to three.
- **TypeScript 5 → 7**, **MUI 7 → 9**, jsdom 26 → 29, and the remaining minor
  and type packages.

### Fixed

Three of the upgrades broke something quietly rather than loudly, which is the
part worth recording:

- **Vitest 4 renamed `deps.optimizer.web` to `deps.optimizer.client`.** The old
  key is ignored without warning, so the prebundling this project relies on
  silently stopped: test import time went from ~26s to ~80s and the heaviest DOM
  spec began timing out.
- Repairing that exposed a second problem. With prebundling working again, the
  Map spec failed, because Leaflet gets a **distinct module instance** when
  prebundled and spying on `L.Map.prototype` no longer intercepts the call
  react-leaflet makes. That test had only ever passed because the optimizer
  config was broken. Leaflet is now excluded from the prebundle list.
- **Vite 8's Rolldown rejects the object form of `manualChunks`**, and Vite 8's
  own `defineConfig` type no longer accepts Vitest's `test` key.

### Added

- **Six specs for `useColorScheme`**, which had none. `@vitest/coverage-v8` 4
  counts statements more precisely, and the apparent drop from 99.4% to 94.0%
  turned out to be a real gap rather than a regression: the media-query
  listener, the scheme changing while the page is open, listener cleanup and the
  missing-`matchMedia` fallback were all untested. Coverage is back to 97.8%.
- **A `Snapshot` typedef**, plus `Country` and `MetricKey`. TypeScript 7 defaults
  `strict` on, and while `strict` itself is pinned false for now, the useful
  findings are fixed: the data snapshot was being passed around as `object`, so
  none of App's property access was checked.

### Known limitations

- Suite runtime roughly doubled. Vitest 4 costs materially more per file to
  construct a test environment on this hardware; capping workers made contention
  worse and reverting jsdom changed nothing. `testTimeout` is raised to 15s after
  that diagnosis rather than instead of it — the heaviest spec measures ~850ms in
  isolation, so the headroom is for contention, not a slow test.
- Enabling `strict` surfaces 51 further findings, mostly implicit-any parameters
  in the specs. Worth doing as its own piece of work.

## [1.2.0] - 2026-08-25

A quality pass over structure, styling, types and documentation, plus the
release and branch tidying that followed.

### Fixed

- **The "New Cases" figure failed WCAG AA.** The amber used for it sat at
  2.01:1 against the card, below even the 3.0 threshold that large text is
  allowed. It is now `#a16207` at 4.92:1, chosen to stay distinguishable from
  the other two metrics on the map. A test now computes the contrast of every
  metric colour and fails below 4.5:1.
- **A country returned without a `countryInfo` object threw** while the dropdown
  was built, taking the list, table and map down with it. The map filter beside
  it already guarded this case.
- **The stat figure was marked up as an `<h2>`**, so screen-reader heading
  navigation announced a bare number with no context, from inside a button.
- **Long country names were clipped.** "United Kingdom of Great Britain and
  Northern Ireland" pushed the figure out of its row.
- Three defects found by turning on type checking: the changelog script still
  carried a fragile entry-point guard because an earlier edit had silently
  failed; an `exact: true` option was passed to Testing Library's `findByRole`,
  which is not part of its API and was being ignored; and `@types/leaflet` was
  missing, so react-leaflet prop types were degrading to empty and validating
  nothing.

### Changed

- **Design tokens.** Colours, spacing and radii moved into
  `src/styles/tokens.css`; no component stylesheet contains a hex literal any
  more. A test parses the stylesheet to prove the JavaScript palette, needed by
  Leaflet and Chart.js, never drifts from it.
- **Dark mode** follows `prefers-color-scheme`. The metric colours are declared
  twice deliberately: no single colour can meet 4.5:1 against both white and a
  dark surface, because the luminance ranges required do not overlap.
- `util.js` was a grab-bag of metric config, formatting, geometry and chart
  transformation; it split into `lib/metrics.js`, `lib/format.js` and
  `lib/chart.js`. Fetching moved out of `App` into a `useSnapshot` hook.
- Component styles moved out of `App.css` and beside their components; `body` is
  styled in one file rather than two; a dead Create React App `code` rule is
  gone; `* { margin: 0 }` became a targeted reset; there is a real
  `:focus-visible` ring; and the single 990px breakpoint became three, so tablet
  widths no longer get the cramped desktop grid.
- **CI now runs on Node 22 and 24.** It previously ran on Node 20, which reached
  end of life on 2026-04-30 and no longer receives security patches. Node 24 is
  what the project is developed on and nothing had been testing it.
- The page description advertised recoveries, which no longer exist, and a
  "120-day" chart that is now 120 weeks.

### Added

- **JSDoc type checking** via `jsconfig.json` and `npm run typecheck`, wired into
  CI. No conversion to TypeScript.
- **Release automation**: `scripts/changelog-section.mjs` extracts a version's
  notes and `.github/workflows/release.yml` publishes them, so release notes are
  read from this file rather than retyped.
- `.gitattributes` normalising line endings, which otherwise depended on each
  contributor's `core.autocrlf` and could break the shell blocks in workflows on
  Linux runners.
- Documentation for the three workflows, and `docs/data-source.md` recording why
  the data is built rather than fetched.

### Notes

- The default branch was renamed from `master` to `main`.
- The weekly data refresh ran unattended for the first time on 2026-08-24 and
  committed the WHO snapshot on its own.

## [1.1.0] - 2026-08-24

### Changed

- **Replaced disease.sh with World Health Organization figures.** disease.sh
  appeared live — its `updated` timestamp always tracked the current day — but
  its upstreams had stopped publishing: JHU CSSE archived on 10 March 2023 and
  Worldometers went quiet. Its cumulative totals were frozen at 2023-03-09, it
  under-reported the WHO case count by roughly 74 million, and its own `/all`
  and `/historical` endpoints disagreed with each other by about 28 million.

  No public API is currently both accurate and usable from a browser: WHO
  serves current data with no CORS headers (preflight returns 403) and only as
  a 26MB CSV, and Our World in Data is CORS-enabled but ships a 17MB file with
  no server-side filtering, and went read-only in March 2026. The aggregation
  therefore runs at build time, where neither constraint applies, and emits a
  40KB snapshot (8KB gzipped) that the app loads in one same-origin request.

- The app now issues **one request for the whole dataset** instead of one per
  country and another per metric. Selecting a country is a local lookup.
- The trend chart covers 120 weeks of newly reported cases or deaths. WHO
  reports per-week counts directly, so the series no longer has to be
  differenced from cumulative totals.
- The country table and map now sort and scale by whichever metric is selected.

### Added

- `scripts/build-data.mjs` and `npm run build:data`, which fetch WHO's weekly
  file, join it with country geometry, and emit the snapshot.
- A scheduled workflow that regenerates the snapshot weekly and commits it only
  when the figures change, after verifying the app still lints, tests and builds.
- A provenance line in the UI naming the source and the date the data covers.

### Removed

- **The Recovered metric.** WHO publishes no recovery figures, so it had no
  source. It is replaced by newly reported cases — the only genuinely current
  signal in the data. The previous source reported `recovered: 0` for most
  countries anyway.

### Known limitations

- WHO reports weekly, and only around 80 countries still report new cases.
  Cumulative totals cover 225 countries; recent activity is far sparser. This
  reflects the state of global COVID reporting rather than a defect.

## [1.0.0] - 2026-08-22

Full modernisation of the original Create React App build, plus fixes for every
defect found in the audit of the initial commit.

### Fixed

- **Map circles rendered in the default Leaflet blue.** `Circle` was given
  react-leaflet v3+'s `pathOptions` while the project ran react-leaflet v2, so
  Leaflet ignored the styling and the cases/recovered/deaths colour coding never
  appeared.
- **No error handling on any request.** A failing or malformed response was
  treated as data; `setLoading(false)` ran only on the success path, so a failure
  left the stat cards spinning forever. Requests now throw on non-2xx and every
  call site handles rejection.
- **Errors from concurrent requests overwrote each other.** The country list and
  the stats request shared one error slot, so whichever settled last cleared the
  other's message. Errors are now scoped per request.
- Missing `key` props on the country dropdown, table rows and map circles.
- `className` templates emitted the literal string `false` when a flag was falsy.
- `InfoBox` ignored the `className` it was passed, and received `isloading`
  where it read `isLoading`.
- A `console.log` after `await` logged the previous country because of a stale
  closure.
- Map zoom never returned to the world view once a country had been selected,
  and "Worldwide" recentred on Delhi rather than the world.
- Table rows were `<tr>`/`<td>` inside a `<div>` with no `<table>` ancestor.
- Rapid country or tab switching could apply responses out of order; all
  requests are now cancelled via `AbortController`.
- Country counts were zero-padded (`000,412` instead of `412`).
- `buildChartData` iterated `data.cases` while reading the selected series, and
  circle radii could evaluate to `NaN` for missing counts.
- **The chart's y-axis repeated the same label.** Formatting every tick as `0a`
  collapsed fractional ticks (6.5, 6.8, 7.0) into an axis reading "7 7 7 7 7",
  and rendered both 1500 and 2000 as "2k". Ticks are now integers, and only
  values past a thousand are abbreviated.
- **The chart's x-axis had no labels at all.** The time scale hardcoded
  `unit: "month"`; Chart.js now selects the unit to suit the range.
- **The chart stayed red for every metric** while the map circles changed
  colour. Both now derive from the same palette entry.
- A country entry returned without a `countryInfo` object threw while the
  dropdown was being built, taking the country list, table and map down with
  it. The adjacent map filter already guarded this; the list did not.
- The stat figure was marked up as an `<h2>`, so screen-reader heading
  navigation announced a bare number ("+1.2k") with no context, from inside a
  button. It is no longer a heading; the card's label is on the button.
- Errors from concurrent requests overwrote one another (see above).

### Changed

- Build tooling: Create React App (`react-scripts` 4) → **Vite 7**.
- React 17 → **19**, using `createRoot`.
- `@material-ui/core` 4 → **`@mui/material` 7**.
- `react-leaflet` 2 → **5**; map recentring now uses `useMap().flyTo`.
- `chart.js` 2 → **4** with `chartjs-adapter-date-fns`; dates are parsed
  explicitly as `M/d/yy` rather than relying on `Date` coercion.
- The 120-day history is fetched once instead of on every tab change.
- Leaflet and Chart.js are lazy-loaded, cutting first-paint JavaScript from
  ~237 KB to ~126 KB gzipped.
- The Font Awesome CDN stylesheet was replaced by a CSS-only spinner that
  respects `prefers-reduced-motion`.
- Data access moved into `src/api.js`; components moved to `src/components/`.
- `eslint-plugin-react-refresh` was registered but enabled no rules; its
  `only-export-components` rule is now on.
- Unit suite runtime cut from ~55s to ~20s by prebundling MUI and Leaflet for
  the test runner, skipping stylesheet processing, and running DOM-free specs in
  the `node` environment instead of paying jsdom's ~5s startup per file. Test
  isolation is retained.

### Added

- Vitest + Testing Library suite (55 specs) with 85% coverage thresholds,
  including regression tests for each bug above. Statement coverage is 99.6%.
- Playwright end-to-end suite (11 specs) driving the real production build in
  Chromium against fixture-stubbed APIs — covering the map's circle colours,
  lazy-chunk loading, keyboard operation, the error banner, a mobile viewport,
  and a check that the console stays free of errors.
- GitHub Actions CI: lint, test with coverage and build on Node 20 and 22, an
  end-to-end job, plus a production dependency audit.
- `ErrorBoundary` around the map and chart panels.
- Accessibility: the stat cards are real buttons with `aria-pressed`, the country
  select has a label, and the table has a screen-reader caption.

### Security

- `npm audit --omit=dev` reports **0 vulnerabilities**, down from the many
  advisories carried by the `react-scripts` 4 dependency tree.

[1.4.0]: https://github.com/imnishant2512/Covid19-tracker/releases/tag/v1.4.0
[1.3.0]: https://github.com/imnishant2512/Covid19-tracker/releases/tag/v1.3.0
[1.2.0]: https://github.com/imnishant2512/Covid19-tracker/releases/tag/v1.2.0
[1.1.0]: https://github.com/imnishant2512/Covid19-tracker/releases/tag/v1.1.0
[1.0.0]: https://github.com/imnishant2512/Covid19-tracker/releases/tag/v1.0.0
