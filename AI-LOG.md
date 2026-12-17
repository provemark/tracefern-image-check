# AI log

This project is built with Claude Code (Anthropic), driven and reviewed by
Maurice van Loon. Every contribution the assistant produces is logged here,
newest at the bottom, in the same commit as the work it describes. What is
*measured* (a command was run) is kept apart from what is *reasoned* (a
conclusion from reading). Decisions are Maurice's; the assistant proposes.

The assistant is not listed as an author in commit metadata; this log and the
README are where the disclosure lives.

## 2026-09-26 — Repository created, start-up decisions (M0.1)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: read the local project brief and start the plugin carefully: walk
  the open decisions one at a time, then set up the repository.
- Produced: `.gitignore` (the local brief, `vendor/`, `node_modules/`, wp-env
  overrides, tool caches, build output, editor files, and `*.key`
  unconditionally); this `AI-LOG.md`; `NOTES.md` with the four decisions
  below and the facts still to be measured. One commit, no remote.
- Read: the verifier's README ("Use", "Public API") and
  `docs/trust-settings.md`; nothing else.
- Measured: the wordpress.org plugins API (`plugins/info/1.2`) returns
  "Plugin not found." for `provemark-c2pa-check`, `provemark-verifier`,
  `provemark-content-credentials-check`, `c2pa-verifier`,
  `content-credentials-check` and `provemark` (published plugins only;
  reserved or pending slugs are not visible there). Local tools: PHP 8.5.8,
  Composer 2.10.2, Node 26.7.0, Docker 29.6.2 with its daemon not running.
- Reasoned, not measured: the wordpress.org guidelines on licences,
  trademarks (guideline 17) and bundled data; that WordPress Playground runs
  PHP as WebAssembly, so its OpenSSL does not prove what a real host does;
  that WordPress's test library and Pest 4 need different PHPUnit versions.
- Decided by Maurice: (1) trust list: bundle the two official C2PA lists with
  their date, an admin-pasted settings JSON replaces them, the DigiCert
  Trusted Root G4 TSA anchor behind its own option, on by default;
  (2) distribution: built wordpress.org-ready, released on GitHub first,
  submission decided after M5; (3) name "Provemark C2PA Check", slug and text
  domain `provemark-c2pa-check`, namespace `Provemark\C2paCheck`, prefix
  `provemark_c2pa_`; (4) tests: Pest for units, wp-env for integration,
  driven through WP-CLI.

## 2026-09-26 — M0.2: an empty plugin

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: a plugin skeleton that loads the verifier and nothing else.
- Produced: `composer.json` (`provemark/c2pa-check`, type `wordpress-plugin`,
  MIT, `php ^8.3`, the only runtime dependency `provemark/c2pa-verifier
  ^0.2.3`, PSR-4 `Provemark\C2paCheck\` from `src/`, `config.platform.php`
  8.3.0 so the lock file resolves for the lowest supported PHP);
  `composer.lock`; `provemark-c2pa-check.php` (plugin header, `ABSPATH`
  guard, Composer autoloader; without `vendor/` one escaped admin notice and
  no fatal error); `LICENSE` (MIT, copied from the verifier); `README.md`
  with the disclosure sentence; `NOTES.md` updated.
- Measured: `composer validate --strict` valid; `composer install` installs
  `provemark/c2pa-verifier` v0.2.3; `php -l` clean. Outside WordPress, with
  stubbed `add_action` / `esc_html__`: with `vendor/` the verifier class
  loads; without it, requiring the file registers one `admin_notices`
  callback that prints the notice, and nothing fatal; without `ABSPATH` the
  file exits before doing anything. The handbook sets no PHP floor for
  plugins; `wp_get_original_image_path()` since 5.3.0; current WordPress
  7.1.2.
- Not measured: activation in a real WordPress. Docker's daemon was not
  running, so that proof moves to M0.3 (wp-env).
- Decided by Maurice: M0.2 as proposed. `Requires at least: 7.1` (only what
  is tested) is the assistant's choice within that approval, open to change.

## 2026-09-26 — M0.2 addendum: activation measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: run Docker through Colima and prove that the empty plugin
  activates in a real WordPress, recorded apart from M0.3.
- Produced: no code. Local environment only: Colima started; a symlink
  `~/.docker/cli-plugins/docker-compose` to Homebrew's `docker-compose`, so
  that `docker compose` (which wp-env calls) resolves.
- Measured, with `WP_ENV_PHP_VERSION=8.3 npx @wordpress/env start` and no
  `.wp-env.json`: WordPress 7.1.2 on PHP 8.3.35. `wp plugin deactivate` and
  `wp plugin activate` both succeed; after activation
  `class_exists(Provemark\C2paVerifier\Verifier\Verifier::class)` is true.
  With `vendor/` moved aside the plugin stays active, nothing fatal, and
  `do_action('admin_notices')` prints the one notice. `vendor/` restored.
- Found: without a config file wp-env mounts the plugin under the folder
  name (`C2PA_Verifier_WP`), not the slug; `.wp-env.json` in M0.3 maps it
  to `provemark-c2pa-check`.
- Decided by Maurice: Colima instead of Docker Desktop; the compose symlink;
  this measurement as its own commit.

## 2026-09-26 — M0.3: test setup and code quality, local

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the verifier's tooling plus what WordPress needs, and a first
  integration test, seen red before green. CI is M0.4.
- Produced: dev dependencies `pestphp/pest` 4.7.8, `laravel/pint` 1.32.1,
  `phpstan/phpstan` 2.2.16, `szepeviktor/phpstan-wordpress` 2.0.4 (with
  `php-stubs/wordpress-stubs` 7.1.0, so PHPStan knows WordPress functions
  without `ignoreErrors`); `pint.json` copied from the verifier;
  `phpstan.neon` (level max, no ignoreErrors); `phpunit.xml` with suites
  Unit and Integration; `tests/Pest.php` with a `wpCli()` helper that runs
  WP-CLI through the local wp-env binary; `tests/Integration/ActivationTest.php`;
  `package.json` pinning `@wordpress/env` 11.16.0; `.wp-env.json` (plugin
  mapped as `provemark-c2pa-check`, PHP 8.3, no tests environment);
  composer scripts `format`, `lint`, `analyse`, `test`, `test:integration`,
  `check` (= lint, analyse, test). Pint reformatted the main plugin file
  (spacing only; the header is unchanged).
- Measured: the first version of the test only asserted `is-active`; with
  `.wp-env.json` in place it stayed red because wp-env does not activate a
  mapped plugin. The test now deactivates, activates and checks
  `is-active`, which is the claim itself. That version: **red** without
  `.wp-env.json` ("Warning: The 'provemark-c2pa-check' plugin could not be
  found. Error: No plugins activated.", 1 failed); **green** with it (1
  passed, 2 assertions), PHP 8.3.35 in the container. `composer check`:
  lint clean, PHPStan max "No errors", unit suite "No tests found" with
  exit 0 under the flag below. Without that flag Pest exits 1 on the empty
  suite. npm 11 blocked the install script of `fs-ext-extra-prebuilt` (a
  wp-env dependency); not approved, and wp-env works without it.
- Decided by Maurice: M0.3 as proposed; for the empty unit suite, the
  temporary `--do-not-fail-on-empty-test-suite` flag, to be removed in M1
  (recorded in `NOTES.md`).

## 2026-09-26 — M0.4: spec template

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the verifier's spec template, adapted to this plugin.
- Produced: `specs/TEMPLATE.md`, copied from the verifier with the same
  structure (Problem, Scope, Behavior, References, API sketch, Open
  questions, Traceability) and four changes: Problem points at `NOTES.md`
  and the WordPress developer documentation as well as the C2PA
  specification; Behavior says which test suite a criterion belongs in and
  spells out this plugin's fail-closed and escaping rules; References gives
  the verifier's `c2pa-verify` as the example oracle, with the WordPress and
  PHP version measured on; the API sketch namespace is `Provemark\C2paCheck`.
- Not taken over: the verifier's `bin/spec-check.php` (a traceability
  checker with its own tests). Reasoned: with an estimated five or six specs
  the Traceability table can be kept by hand; it can be added later.
- Measured: nothing; documentation only.
- Decided by Maurice: M0.4 as proposed, without `spec-check.php`.

## 2026-09-26 — M0.5: Plugin Check and readme.txt

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: run WordPress's Plugin Check as a test, seen red first, and add a
  `readme.txt` in wordpress.org format.
- Produced: Plugin Check 2.1.0 pinned in `.wp-env.json` by download URL;
  `tests/Integration/PluginCheckTest.php` (no ERROR or WARNING rows, and
  "Checks complete" in the output), with development files excluded by
  name; `readme.txt` (no `Contributors` line: no wordpress.org account);
  `NOTES.md` updated.
- Measured: Plugin Check on the working tree without `readme.txt`: it read
  `README.md` as the readme and gave three errors (`missing_readme_header_tested`,
  `no_license`, `no_stable_tag`) and one warning (short description over
  150 characters); it also flagged `.wp-env.json`, `.gitignore`, `.idea/`
  (hidden files) and `AI-LOG.md`, `NOTES.md` and a local gitignored file (unexpected
  markdown). With the exclusions the test was **red** on the readme
  findings only (1 failed); with `readme.txt` **green** (2 passed,
  4 assertions), "Success: Checks complete. No errors found."; `License: MIT`
  accepted. A probe file with an unescaped `echo $_GET[...]` gave one error
  and four warnings in `src/` and nothing in `vendor/`: Plugin Check does
  not scan `vendor/`, so the shipped verifier is not covered (open for M5).
  `wp dist-archive` is not available in wp-env's WP-CLI. `composer check`
  green.
- Decided by Maurice: M0.5 as proposed; no wordpress.org account, GitHub
  only for now; exclude development files in the test until M5 checks the
  built release.

## 2026-09-26 — M0.6: CI on GitHub

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: CI with the same commands as locally on PHP 8.3, 8.4 and 8.5, in
  a private repository `provemark/c2pa-check`.
- Produced: `.github/workflows/ci.yml` with three jobs: `check` (composer
  validate, install from the committed lock, `composer check`) and
  `integration` (wp-env with `WP_ENV_PHP_VERSION` from the matrix, a step
  that fails unless the container's PHP equals the matrix version, then
  `composer test:integration`), both on 8.3/8.4/8.5 with `fail-fast: false`
  on `ubuntu-24.04`; and `all-green`, which succeeds only when both
  succeeded. `npm ci --ignore-scripts` so that every npm version behaves as
  npm 11 did locally. Action versions: checkout v7, cache v6 and
  setup-php v2 as in the verifier; setup-node v7 (latest release, measured).
- Also, before the first push: the Plugin Check test named a local
  gitignored file in its exclusion list, and the M0.5 log entry named it
  too. The test now excludes whatever git ignores in the plugin root
  (`git ls-files --others --ignored --exclude-standard`) and `.github/`;
  the M0.5 commit was amended, as it had never been pushed.
- Measured locally: the version check prints `8.3` in the container and
  `grep -x '8.5'` on it exits 1; YAML parses; integration tests green,
  `composer check` green. The CI run itself is measured after the push and
  recorded in the next entry.
- Decided by Maurice: M0.6 as proposed; the repository private under
  `provemark`.

## 2026-09-26 — M0.6: first CI runs

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: get the first CI run green; nothing reverted silently.
- Measured: run 36221589081 (`e152697`): `integration` **green** on PHP
  8.3, 8.4 and 8.5, and the version step passed, so `WP_ENV_PHP_VERSION`
  does override `.wp-env.json`; `check` **red** on all three: "Path
  .../src does not exist" (git keeps no empty directory; locally `src/`
  existed). Fix one, `src/.gitkeep` (`bc88fee`): `composer check` green in
  a clean clone, but run 36221758918 then had `check` green and
  `integration` **red** on all three: Plugin Check "ERROR, hidden_files" on
  `src/.gitkeep`, which would ship. The clean-clone check had covered only
  `composer check`, not the integration suite.
- Produced: `src/.gitkeep` removed again; `src` taken out of
  `phpstan.neon`'s paths until M1 adds the first class (recorded under
  Temporary measures in `NOTES.md`). Locally, with no `src/` present as in
  CI: `composer check` green, integration 2 passed.
- Decided by Maurice: nothing new; a fix within M0.6.

## 2026-09-26 — M1.0: which file is the original at upload

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: measure, before SPEC-001, which hook and function give the
  untouched uploaded file on every upload route, including WordPress
  7.1's client-side media processing.
- Produced: `notes/m1-original-file.md` (method, results, conclusion, the
  probe's source); `notes` added to the Plugin Check test's excluded
  development directories (reasoned: notes never ship; not seen red).
  The probe itself ran as a must-use plugin through an untracked
  `.wp-env.override.json` and was removed afterwards, with the fixture
  copies and the application password used for the REST route.
- Measured: see the note. In short: at `add_attachment`,
  `get_attached_file()` was the uploaded file, byte-identical, on all 23
  uploads over WP-CLI, REST, Media → Add New and the block editor with
  client-side processing on and off; later hooks see `-scaled`;
  `wp_get_original_image_path()` returns `-scaled` in some intermediate
  metadata hooks; `wp_handle_upload` fires for every image size the
  browser sideloads. Client-side processing is on by default for HTTPS
  sites in Chromium 137+ on block editor screens (read in core, and
  `crossOriginIsolated` measured in Chrome 153). Verification took
  12–40 ms and 6 MB peak memory in the container.
  Also: CI run 36221904321 on `ac72565` (end of M0) was green on all
  jobs.
- Not measured: the `-rotated` case (no fixture with an EXIF
  orientation); the Media Library modal inside the block editor; HEIC
  (out of scope; converted in the browser before upload, read in core).
- Browser: Chrome through the browser extension, logged in to the local
  wp-env site with wp-env's default test account.
- Decided by Maurice: the measurement as proposed.

## 2026-09-26 — SPEC-001 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: write SPEC-001 (verify on upload, store the result) from the M1.0
  measurement, status `draft`, for Maurice to approve.
- Produced: `specs/SPEC-001-verify-on-upload.md`: `add_attachment` on
  `get_attached_file()`, JPEG/PNG/WebP only, no trust settings until
  SPEC-004; the stored entry's keys; nine acceptance criteria (four error
  paths); an illustrative API (`Outcome`, `Checker`, `UploadHook`); three
  non-blocking open questions (remote manifests, hook priority, codes for
  `Valid`).
- Measured, for the spec: with v0.2.3 an unsigned file reports
  `hasManifest` false and state `Invalid` with no statuses; a 12-byte
  truncated JPEG reports `hasManifest` true, `Invalid` with
  `StatusCode::GeneralError`; `signatureInfo` holds `alg`, `issuer`,
  `common_name`, `cert_serial_number` and `time` only when the timestamp
  validated; the CLI prints `signature_info` inside the active manifest,
  not at the top level; `InstalledVersions::getPrettyVersion()` gives
  `v0.2.3`.
- Decided by Maurice: pushing to the private repository without asking
  for each commit within M1. The spec itself awaits approval.

## 2026-09-26 — SPEC-001 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: take the three proposals and mark the spec approved.
- Produced: SPEC-001 status `approved`; the three open questions resolved
  as proposed (remote manifest: `none` plus `remote_manifest_url`; hook
  priority 10; `codes` for `Invalid` only); a `remote_manifest_url` key and
  AC10 for it.
- Measured: `writers/adobe-20260304-photoshop-remote-manifest.jpg` gives
  `has_manifest` false, state `Invalid`, no statuses, and a
  `remoteManifestUrl` on `cai-manifests.adobe.com`, with v0.2.3.
- Decided by Maurice: SPEC-001 approved, with the three proposals.

## 2026-09-26 — SPEC-001 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: implement the approved SPEC-001, tests first and seen red.
- Produced: `src/Outcome.php`, `src/Checker.php`, `src/UploadHook.php`;
  the main plugin file registers the hook (and lost its global variable);
  unit tests `OutcomeTest`, `CheckerTest`, `NoNetworkTest`; integration
  test `UploadTest`; oracle helpers in `tests/Pest.php` (the CLI's report
  turned into the expected entry); fixtures copied from the verifier with
  a README naming source and licence (one CC BY-SA 4.0, one MIT with its
  licence file); `tests/tmp/` gitignored. `src` back in `phpstan.neon` and
  the empty-suite flag removed, as `NOTES.md` required. Traceability filled.
- Measured: before any `src/` code, unit **red** (20 failed, "Class ... not
  found") and integration **red** (12 failed); AC5 and the no-network check
  were green before code, as a criterion about what must not happen cannot
  fail when nothing happens. After: `composer check` green (21 unit tests,
  also with `--parallel`), integration 16 passed, Plugin Check clean.
- Found on the way, each fixed at the source:
  - Pest defines `fixture()`; the helper is `fixturePath()`.
  - wp-env wraps WP-CLI output in status lines; `wpCli()` drops them.
  - `result->statuses` holds successes and informational codes too; the
    CLI's `validation_status` (which AC3 compares with) holds failures
    only, active manifest first. `codes` now comes from
    `toArray()['validation_status']`. The spec's table row still says
    "every status": an amendment is proposed to Maurice, not made.
  - Plugin Check flagged `fopen`/`fclose` (WP_Filesystem has no stream API;
    the verifier takes a stream): a `phpcs:ignore` on those two lines with
    the reason. And the main file's global variable: removed.
  - Pest's `arch()->not->toUse()` did not see a namespaced call to
    `wp_remote_get` (a planted call left it green); replaced by a token scan,
    seen red with the planted call and green without.
  - PHPStan max: mixed values from JSON and `toArray()` narrowed with
    checks; the verifier default is a typed static method, not an inline
    `@var`.
- Decided by Maurice: SPEC-001 approved earlier; the `codes` amendment and
  the `phpcs:ignore` are put to him.

## 2026-09-26 — SPEC-001 implemented; M1 done

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: apply the `codes` amendment and mark SPEC-001 implemented.
- Produced: SPEC-001 amendment 1 (`codes` are the report's
  `validation_status` failures, as the CLI gives them); status
  `implemented`.
- Measured: CI run 36223978023 on the SPEC-001 commit green on all jobs
  (check and integration, PHP 8.3 / 8.4 / 8.5).
- Decided by Maurice: amendment 1; the `phpcs:ignore` on `fopen`/`fclose`
  in `Checker` (WP_Filesystem has no stream API); SPEC-001 implemented.

## 2026-09-26 — M2.0 measured, SPEC-002 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: measure where the result can be shown, then draft SPEC-002.
- Produced: `notes/m2-where-to-show.md`; `specs/SPEC-002-show-the-result.md`
  (status `draft`): a list-mode column and an attachment-details row,
  wording per state, `Display::text()` that replaces control and Unicode
  direction characters by U+FFFD before `esc_html`, nine criteria (two
  error paths plus a malformed-entry path), three non-blocking open
  questions.
- Measured: `manage_media_columns` / `manage_media_custom_column` give a
  visible column in list mode; `attachment_fields_to_edit` gives a row on
  Edit Media, in the Media Library modal and in the block editor's
  `wp.media` modal. Read in core: `get_compat_media_markup()` inserts an
  `html` field and its label unescaped.
- Also: PhpStorm on this machine did not resolve WordPress functions; the
  WordPress stubs file (5.7 MB) is above PhpStorm's default 2.5 MB indexing
  limit. `idea.max.intellisense.filesize=8000` was added to Maurice's
  PhpStorm custom properties, and Maurice enabled PhpStorm's WordPress
  integration pointing at wp-env's WordPress; afterwards PhpStorm reported
  no undefined WordPress functions in `src/UploadHook.php`.
- Decided by Maurice: M2 approach as proposed; pushing within M2 without
  asking per commit. The spec awaits approval.

## 2026-09-26 — SPEC-002 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: take the three proposals and mark SPEC-002 approved.
- Produced: SPEC-002 status `approved`, open questions resolved as proposed
  (no codes for `Valid`; `signed_at` shown as is, escaped; wording as
  drafted).
- Measured: nothing.
- Decided by Maurice: SPEC-002 approved with the three proposals.

## 2026-09-26 — SPEC-002 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: implement the approved SPEC-002, tests first and seen red.
- Produced: `src/Display.php` (wording, reading a stored entry strictly,
  `text()`: controls and direction characters to U+FFFD, then `esc_html`),
  `src/MediaScreens.php` (column and attachment-details row, output also
  through `wp_kses_post`); typed class constants in `UploadHook` and
  `Outcome`; `tests/Integration/DisplayTest.php`; the WP-CLI helpers moved
  from `UploadTest.php` to `tests/Pest.php` (shared by two files, so
  parallel runs see them) with render helpers (`columnHtml`,
  `detailsHtml`, `visibleText`, `activeMarkup` via DOMDocument).
  Traceability filled.
- Measured: before `src/Display.php` and `src/MediaScreens.php`, the 25
  SPEC-002 tests **red** (empty output). After: integration 41 passed,
  `composer check` green (unit 21, also parallel), Plugin Check clean.
  Removing `esc_html` and the character filter from `Display::text()` made
  AC6 (3 cases) and AC7 **red**, so those tests bind the escaping; restored.
- Found on the way: Plugin Check requires the text domain as a string
  literal in every call (`NonSingularStringLiteralDomain`), so no constant;
  wp-env appends its status line to output without a trailing newline,
  now stripped in `wpCli()`; PHPStan could not narrow types through a
  boolean helper, so the entry fields are checked inline with `is_string`.
- Also: PhpStorm reported `it` / `expect` as undefined in the tests: the
  `vendor/` packages are excluded folders in the IDE project but missing
  from its PHP include path (only the two wp-env WordPress folders are
  there). Maurice to enable "Add packages as libraries" under Settings →
  PHP → Composer; `.idea/` is not edited by the assistant.
- Decided by Maurice: nothing new in this step.

## 2026-09-26 — IDE warnings in the tests

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: no yellow (undefined) functions in the test files in PhpStorm.
- Produced: in the untracked `.idea/` (backups kept outside the repo): the
  62 `vendor/` packages PhpStorm had excluded added to its PHP include path,
  and `tests/` marked as a test source root. In the repository: `ext-dom`
  and `ext-libxml` under `require-dev` (the tests use `DOMDocument`); a
  character class instead of a one-character alternation in `wpCli()`;
  needless braces in interpolated strings removed; the deliberately
  hostile HTML constant in `DisplayTest` marked `// language=TEXT`.
- Measured, through PhpStorm's own inspections: `UploadTest.php`,
  `DisplayTest.php`, `OutcomeTest.php`, `src/Display.php`,
  `src/MediaScreens.php` report nothing; `tests/Pest.php` reports only
  "Can be replaced with 'array'" on four `array<mixed>` docblocks, kept
  because PHPStan at level max requires the value type. `composer check`
  green, integration 41 passed.
- Decided by Maurice: no undefined functions shown in the IDE.

## 2026-09-26 — Faster integration tests

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the integration jobs in CI take long; make them faster.
- Produced: `wpCli()` in `tests/Pest.php` runs `docker exec` on this
  project's wp-env cli container (found by its Compose project label)
  instead of `wp-env run cli`; same user and working directory (the
  container's own, as `wp-env run` uses).
- Measured: one `wp eval` call 1.09 s through `wp-env run`, 0.23 s through
  `docker exec`. Local integration suite 84 s → 27 s (41 passed both
  times). CI before (run 36225996963): integration jobs 202–236 s, of
  which `env:start` 91 s and the tests 86 s (PHP 8.3). After (run
  36226386706): jobs 153–175 s, `env:start` 88 s, tests 41 s. Starting
  wp-env is left as it is.
- Not in the commit that made the change (`Run WP-CLI in the tests through
  docker exec`): this entry, which needed the CI measurement; added here.
- Decided by Maurice: the CI speed-up first.

## 2026-09-26 — SPEC-001 amendment 2: backslashes kept

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: fix the lost backslashes in stored entries, with a test first.
- Produced: `UploadHook` stores both the provisional and the final entry
  through `wp_slash()`; SPEC-001 amendment 2 and AC11; a test file made at
  run time (`backslashRemoteManifestJpeg()`: the remote-manifest fixture
  with one `/` of its XMP URL replaced by `\`, same length, no signature
  involved); AC11 in `tests/Integration/UploadTest.php`; Traceability row.
- Measured: the verifier returns the URL with the backslash. Before the
  fix AC11 **red**: stored `.../manifestsurn-c2pa-...` against
  `.../manifests\urn-c2pa-...`. After: integration 42 passed,
  `composer check` green.
- Decided by Maurice: start with the backslash fix; commit locally, do not
  push until he says so.

## 2026-09-26 — SPEC-002 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-002 implemented (Traceability was filled when it was
  built).
- Produced: SPEC-002 status `implemented`.
- Measured: nothing new; the SPEC-002 build and CI results are in the
  entries above.
- Decided by Maurice: SPEC-002 implemented; not pushed yet.

## 2026-09-26 — M3.0: AI source types measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: prepare M3 (the AI label).
- Produced: `notes/m3-ai-label.md`.
- Measured: see the note: where `digitalSourceType` sits in `toArray()`;
  one `Valid` AI fixture (OpenAI PNG), one `Invalid` one (Amazon Titan
  PNG), `compositeWithTrainedAlgorithmicMedia` only in an `Invalid` c2pa-rs
  fixture; every IPTC URI in both fixture trees uses `http://cv.iptc.org/`.
- Decided by Maurice: prepare M3; not pushed.

## 2026-09-26 — SPEC-003 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: draft SPEC-003 (the AI label) from the M3.0 measurement.
- Produced: `specs/SPEC-003-ai-label.md` (status `draft`): an `ai` key in
  the stored entry from `toArray()`, the label gated on `Trusted` /
  `Valid`, seven criteria (three error paths), two non-blocking open
  questions (wording and place; keeping schema 1).
- Measured: nothing new.
- Decided by Maurice: only the exact `trainedAlgorithmicMedia` URI counts
  (not composite); it counts in any action of the active manifest. Not
  pushed.

## 2026-09-26 — SPEC-003 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: take the two proposals and mark SPEC-003 approved.
- Produced: SPEC-003 status `approved`, open questions resolved as proposed.
- Measured: nothing.
- Decided by Maurice: SPEC-003 approved (label wording and place; schema
  stays 1). Not pushed.

## 2026-09-26 — SPEC-003 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: implement the approved SPEC-003, tests first and seen red.
- Produced: `Outcome` stores `ai` (the exact IPTC trainedAlgorithmicMedia
  URI in any action of the active manifest's `c2pa.actions` /
  `c2pa.actions.v2`, read from `toArray()`); `Display` shows
  "AI-generated (signed)" only for `Trusted` / `Valid` with `ai` true, and
  treats a non-boolean `ai` as unreadable. Tests `tests/Unit/AiTest.php`,
  `tests/Integration/AiLabelTest.php`; the oracle `expectedEntry()` now
  derives `ai` from the CLI's output; `sampleEntry()` moved to
  `tests/Pest.php` for both display test files; `tamperedOpenAiPng()`
  (one IDAT byte changed, CRC recomputed); fixtures OpenAI PNG (MIT),
  Amazon Titan PNG (Apache-2.0) and c2pa-rs `ocsp.jpg` (Apache-2.0 OR MIT)
  with their licence files; fixture README updated. Traceability filled.
- Measured: the tampered OpenAI PNG is `Invalid` at the CLI
  (`assertion.dataHash.mismatch`). Before the code: unit 15 failed,
  integration 13 failed (the new criteria, and SPEC-001's comparisons now
  expecting `ai`); the "no label" cases and the `->store` scan were green,
  as nothing was shown. After: `composer check` green (unit 29, also
  parallel), integration 51 passed. Removing the state gate from
  `showsAiLabel()` made AC2, AC3 and AC5 (Invalid, none, error) **red**;
  a planted `$report->store` made AC7 **red**; both restored.
- Decided by Maurice: SPEC-003 approved earlier; not pushed.

## 2026-09-26 — SPEC-003 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-003 implemented.
- Produced: SPEC-003 status `implemented` (Traceability filled when built).
- Measured: nothing new.
- Decided by Maurice: SPEC-003 implemented; not pushed.

## 2026-09-26 — M4.0: trust lists measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: prepare M4 (trust settings).
- Produced: `notes/m4-trust-settings.md`. The lists and the DigiCert root
  were fetched into a scratch directory, not into the repository.
- Measured: see the note: list sizes and commit (`99927ca`, 2026-08-14),
  DigiCert fingerprint equal to the verifier's docs; verdicts without
  settings, with the C2PA lists, and with DigiCert added (Pixel 10 and
  OpenAI become Trusted; Amazon Titan and c2pa-rs `ocsp.jpg` become Valid
  only with DigiCert); the CLI agrees; about 10 ms to parse the settings.
- Decided by Maurice: prepare M4; not pushed.

## 2026-09-26 — SPEC-004 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: draft SPEC-004 (trust settings) from the M4.0 measurement.
- Produced: `specs/SPEC-004-trust-settings.md` (status `draft`): bundled
  lists in `trust/` (commit `99927ca`, 2026-08-14) with DigiCert, custom
  JSON replacing them, `trust` recorded and shown per image, a settings
  page, an admin notice when a check ran without settings, SPEC-003
  amendment 1 in scope; nine criteria (two error paths); two
  non-blocking open questions.
- Measured: nothing new.
- Decided by Maurice: SPEC-003 AC2 to run with DigiCert off; without
  buildable settings, check without them and record it; record and show
  the trust source; a settings page of its own. Not pushed.

## 2026-09-26 — SPEC-004 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: take the two proposals and mark SPEC-004 approved.
- Produced: SPEC-004 status `approved`, open questions resolved as proposed.
- Measured: nothing.
- Decided by Maurice: SPEC-004 approved (183 days; warning on the
  settings page only). Not pushed.

## 2026-09-26 — SPEC-004 built (tests first); SPEC-003 amendment 1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: implement the approved SPEC-004, tests first and seen red.
- Produced: `trust/` (the two C2PA lists from commit `99927ca`,
  2026-08-14, and the DigiCert Trusted Root G4, with `trust/README.md`:
  source, commit, CC BY 4.0 attribution, fingerprint); `src/TrustConfig.php`
  (custom settings replace everything, else the bundled lists with or
  without DigiCert, by the verifier's recipe; `none` when nothing can be
  built; `isStale()` at 183 days); `src/SettingsPage.php` (Settings → C2PA
  Check, settings registered on `init` so validation also covers
  `update_option()`, custom option created with autoload off, the notice
  while checks run without settings); `Checker` and `Outcome` take the
  settings and record `trust`; `UploadHook` writes the provisional entry
  before reading the trust lists; `Display` names the trust source and
  treats an unknown `trust` value as unreadable; `readme.txt` gains a
  "Trust lists" section with the attribution and a current description.
  Tests `tests/Unit/TrustConfigTest.php`, `tests/Integration/TrustTest.php`;
  the integration oracle now runs the CLI with the default settings file;
  SPEC-003 AC2 runs with DigiCert off (amendment 1). Fixtures: the Pixel 10
  photo (public domain) and the c2pa-rs public test roots. Traceability
  filled.
- Measured: custom settings with only the test roots make
  `fixture-signed.jpg` Trusted and leave the Pixel photo Invalid (CLI).
  Before the code: unit 8 failed, integration 22 failed; AC7 without a
  `trust` key, AC9 and SPEC-003 AC2 were green before the code. After:
  `composer check` green (unit 37, also parallel), integration 66 passed,
  Plugin Check clean. Mutations, each restored and checked with `cmp`:
  `isStale()` always true made AC9 **red**; skipping validation made both
  AC5 cases **red**; dropping `esc_textarea` made AC8 **red**.
- Found on the way: registering the settings on `admin_init` would leave
  `update_option()` outside the page unvalidated, and `wp eval` never runs
  `admin_init`; the provisional entry was first written after reading the
  trust lists, moved before them.
- Decided by Maurice: SPEC-004 approved earlier, SPEC-003 amendment 1
  chosen earlier; not pushed.

## 2026-09-26 — SPEC-004 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-004 implemented.
- Produced: SPEC-004 status `implemented` (Traceability filled when built).
- Measured: nothing new.
- Decided by Maurice: SPEC-004 implemented; not pushed.

## 2026-09-26 — M5.0: packaging measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: prepare M5 (packaging).
- Produced: `notes/m5-packaging.md`.
- Measured: a `git archive` build with `composer install --no-dev` has a
  4.0 MB `vendor/`, most of it the verifier's docs, notes, specs, bin and
  logs, which its `.gitattributes` ships on purpose; the repository has no
  `.gitattributes` yet, so an archive would carry tests and tooling;
  Plugin Check takes a plugin name only, always excludes `vendor/`, and
  has `--slug`.
- Decided by Maurice: SPEC-004 implemented; prepare M5; not pushed.

## 2026-09-26 — SPEC-005 and SPEC-006 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: prepare M5 after Maurice's two decisions.
- Produced: `specs/SPEC-005-uninstall.md` (draft: `uninstall.php` removes
  the entries and the three options; deactivation keeps them; three
  criteria) and `specs/SPEC-006-release-build.md` (draft: `.gitattributes`,
  `composer build` with the verifier trimmed to what runs, a clean second
  wp-env with the zip, Plugin Check on the build with nothing excluded, a
  WPCS baseline for the shipped verifier, CI, screenshots; five criteria;
  two non-blocking open questions); `notes/m5-packaging.md` extended with
  the WPCS scan and the decisions.
- Measured: WPCS 3 security sniffs on the verifier's `src/` (v0.2.3): 641
  findings in 10 sources, 608 of them exception messages with interpolated
  values; `wp-env start --config` exists.
- Decided by Maurice: the zip carries only what runs; the shipped verifier
  is checked with the WPCS security sniffs directly. Not pushed.

## 2026-09-26 — SPEC-005 and SPEC-006 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark both approved, with the two proposals of SPEC-006.
- Produced: SPEC-005 and SPEC-006 status `approved`; SPEC-006's open
  questions resolved as proposed (WPCS under `require-dev`; release job on
  PHP 8.3).
- Measured: nothing.
- Decided by Maurice: both approved. Not pushed.

## 2026-09-26 — SPEC-005 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build the approved SPEC-005, tests first.
- Produced: `uninstall.php` (guarded by `WP_UNINSTALL_PLUGIN`; deletes
  every `_provemark_c2pa_result` entry and the three options), in
  `phpstan.neon`'s paths; `tests/Integration/UninstallTest.php`,
  `tests/Unit/UninstallFileTest.php`; SPEC-005 Traceability filled; the
  status stays `approved` until Maurice marks it implemented.
- Measured: WordPress's `uninstall_plugin()` defines the constant,
  includes `uninstall.php` and deletes no files; the tests use it, never
  `wp plugin uninstall` (which deletes the plugin folder, here the working
  tree). Before the file: AC1 and AC3 **red**, AC2 green (nothing deletes
  on deactivation). After: integration 68 passed, `composer check` green
  (unit 38). Found on the way: `$wpdb->get_var()` returns null for an
  existing empty value, so the first version of AC1 could not see a
  leftover DigiCert row stored as ''; now read with `get_row()`. With the
  DigiCert `delete_option` removed, AC1 is **red**; restored.
- Decided by Maurice: SPEC-005 approved; not pushed.

## 2026-09-26 — SPEC-006 in progress: build, clean environment, release tests

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build the approved SPEC-006, tests first.
- Produced: `.gitattributes` (export-ignore for everything that does not
  ship); `tools/build.sh` (`composer build`: `git archive` of HEAD with the
  working tree's attributes, `composer install --no-dev` from the lock,
  the verifier trimmed to `src/`, `LICENSE`, `composer.json`, `vendor/bin`
  removed, zipped); `.wp-env.release.json` (a clean WordPress on port 8890
  with Plugin Check, `build/` and `tests/Fixtures` mapped); `npm run
  release:start`; a `Release` test suite (`tests/Release/ReleaseTest.php`,
  `composer test:release`); `tests/wpcs-verifier-baseline.json`;
  `wp-coding-standards/wpcs` 3.4.1 under `require-dev`; `cliContainer()`
  and `wpCli()` take the environment variant; a `release` CI job (PHP 8.3)
  that `all-green` waits for; the development Plugin Check test and its
  exclusion list removed (Plugin Check now runs on the build); `NOTES.md`
  temporary measures closed; SPEC-006 amendment 1 proposed.
- Measured: wp-env names a `--config` variant's project
  `wp-env-<folder>-<variant>-<hash>` (read in its `load-config.js`), and
  the two environments run side by side. Release tests **red** before the
  build existed (the zip could not be installed). The zip is 244 KB
  (928 KB unpacked, against 4.0 MB for Packagist's verifier). Plugin Check
  on the build warned `missing_composer_json_file`, so `composer.json`
  ships (amendment 1, proposed). The WPCS baseline recorded from the build
  is 641 findings in 10 sniffs, equal to the reviewed scan. All six release
  tests green, including the planted `echo $_GET` breaking the baseline.
- Still open in SPEC-006: screenshots; CI not yet run (not pushed).
- Decided by Maurice: SPEC-006 approved; amendment 1 awaits his approval.

## 2026-09-26 — Details as badge and rows (SPEC-002 amendment 1, SPEC-004 amendment 1)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: Maurice found the verifier text under the attachment details
  poorly laid out (Edit Media); he chose "badge and rows" from two
  mock-ups.
- Produced: `Display` renders the verdict as a badge with a Dashicon
  (decoration, `aria-hidden`) and the AI label as a second badge, and the
  facts as a `<dl>` (Signer, Signed at, Codes, Refers to, Reason, Checked,
  Trust list); `assets/admin.css` (WordPress admin palette), enqueued by
  `MediaScreens::enqueueStyle()` on admin screens with `dashicons`; tests
  updated to the new texts, plus two amendment tests; amendments in
  SPEC-002 and SPEC-004.
- Measured: with the tests updated first, 15 **red**; after the change,
  integration 69 passed and `composer check` green. In Chrome, Edit Media
  for a Trusted AI image and an Invalid one, and the list column, render
  as intended. Firing the whole `admin_enqueue_scripts` in WP-CLI triggers
  core warnings (no admin screen), so the test calls the plugin's own
  callback. Also seen: the uninstall test (SPEC-005 AC1) deletes every
  stored result in the development environment, so earlier uploads there
  show "Not checked" after a test run.
- Decided by Maurice: badge and rows. Not pushed.

## 2026-09-26 — SPEC-006 finished: screenshots, README, amendment 1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: finish SPEC-006; Maurice approved amendment 1 (`composer.json`
  ships, as Plugin Check requires next to `vendor/`).
- Produced: three screenshots in `docs/screenshots/` (the Media Library
  column, the attachment details of the OpenAI image in the media modal,
  the settings page), made in Chrome on the clean release environment with
  five fixtures uploaded under plain titles; `README.md` rewritten (what
  the plugin does, the screenshots, how to build and test); SPEC-006
  amendment 1 marked approved and Traceability filled. Earlier, in a
  separate commit: `assets/admin.css` added to AC1's required files.
- Measured: an empty fixed layer with the highest z-index covered part of
  the list in the first screenshots; it disappeared on reload and was not
  part of the plugin; the list was taken again with two WordPress columns
  hidden for the release environment's test user. Release tests re-run on
  a build of this commit (below, in the reply).
- Decided by Maurice: finish SPEC-006 first; amendment 1 approved. Not
  pushed.

## 2026-09-26 — SPEC-005 and SPEC-006 implemented; M5 done

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-005 and SPEC-006 implemented, and push.
- Produced: both specs `implemented` (Traceability filled when built).
- Measured: before this commit, locally: `composer check` green (unit 38),
  integration 69 passed, release 6 passed on a build of `14c9675`. The CI
  result of the push is recorded in the next entry.
- Decided by Maurice: both implemented; push the local commits to the
  private repository.

## 2026-09-26 — Pushed; SPEC-007 preparation measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: Maurice cannot sort by Content Credentials yet; start SPEC-007.
- Measured: CI run 36229356436 on the pushed commits: every job green,
  including the new release job (120 s) and integration on PHP 8.3, 8.4
  and 8.5 (205–226 s). For SPEC-007, see `notes/m6-sort-filter.md`: the
  list screen id is `upload`, `restrict_manage_posts` fires above the
  list, grid mode filters over AJAX; writing one meta value costs
  0.23 ms per attachment (1 173 in 266 ms), a sorted page of 20 takes 3 ms.
- Produced: `notes/m6-sort-filter.md`.
- Decided by Maurice: SPEC-005 and SPEC-006 implemented; pushed; start
  SPEC-007. This commit is not pushed.

## 2026-09-26 — SPEC-007 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: draft SPEC-007 (sort and filter by Content Credentials).
- Produced: `specs/SPEC-007-sort-and-filter.md` (status `draft`): two index
  keys written with every entry, a sortable column (good to nothing), a
  filter select in list mode, a batched backfill (500 per admin request),
  SPEC-005 amendment 1 for uninstall; seven criteria (one error path); one
  non-blocking open question.
- Measured: nothing new.
- Decided by Maurice: list mode only; automatic backfill in batches; sort
  order from good to nothing. Not pushed.

## 2026-09-26 — SPEC-007 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-007 approved with the proposal for the select's wording.
- Produced: SPEC-007 status `approved`.
- Measured: nothing.
- Decided by Maurice: SPEC-007 approved. Not pushed.

## 2026-09-26 — SPEC-007 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build the approved SPEC-007, tests first.
- Produced: `src/Index.php` (the two index keys, derived through
  `Display::classify()` so they match what the display shows; a batched
  backfill), `src/MediaSort.php` (sortable column, the select on
  `restrict_manage_posts`, the query change in `pre_get_posts` with an
  allowlist, the ORDER BY built from constants with `%i` / `%s`
  placeholders, the backfill on `admin_init`); `UploadHook` indexes each
  stored entry; `uninstall.php` removes the index (SPEC-005 amendment 1);
  `tests/Integration/SortFilterTest.php`; the uninstall test extended;
  test helpers `indexOf()`, `listedIds()`, and `attachmentWithEntry()` now
  indexes. Traceability filled; status stays `approved` until Maurice
  marks it implemented.
- Measured: in the media list `restrict_manage_posts` fires with
  `$which === 'bar'` (read in core). Before the code, 15 SPEC-007 tests
  **red**; the "ignore" cases and "no select on other post types" were
  green, as nothing happened. After: integration 87 passed, `composer
  check` green. Letting `chosen()` accept any string turned the SQL and
  state-name cases of AC4 **red**; using the raw AI flag in `classify()`
  turned AC1 **red**; both restored.
- Found on the way: failed AC6 runs left 3 600 test attachments behind
  (removed by title in SQL); 1 200 attachments with one title made
  WordPress search ever longer for a free slug (121 s), so each gets a
  unique `post_name` (5 s) and the test cleans up in `finally`; PHPStan
  needed `wpdb` narrowed with `instanceof` and table names through `%i`.
- Decided by Maurice: SPEC-007 approved earlier. Not pushed.

## 2026-09-26 — SPEC-007: Plugin Check on the build

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: (continuing SPEC-007) the release tests after the build.
- Measured: Plugin Check on the build warned about `$_GET` without
  `wp_unslash()` / sanitizing, a direct database query in the backfill,
  and then a possibly slow `meta_query`. Changed: the three request values
  are read in one place as `sanitize_text_field(wp_unslash($_GET[...]))`
  (text, not `sanitize_key()`, which lowercases and would have let
  `Trusted` through as `trusted`, against AC4: a new test through the real
  request, seen **red** with `sanitize_key()`); the backfill uses
  `get_posts()` with a meta query (`phpcs:ignore` on its slow-query sniff,
  with the reason). After: release 6 passed, integration 88 passed,
  `composer check` green. This entry is amended into the commit
  "Satisfy Plugin Check on the request and the backfill query"; the commit
  before it ("Sanitize the list request…") has no entry of its own.
- Decided by Maurice: nothing new. Not pushed.

## 2026-09-26 — SPEC-007 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-007 implemented and push.
- Produced: SPEC-007 status `implemented`.
- Measured: locally before this commit: `composer check` green (unit 38),
  integration 88 passed, release 6 passed. The CI result of the push goes
  in the next entry.
- Decided by Maurice: SPEC-007 implemented; push.

## 2026-09-26 — Integration tests in their own environment

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: move the integration tests out of Maurice's development
  environment (the uninstall test emptied it on every run, and the tests
  left thousands of attachments there).
- Produced: `.wp-env.test.json` (port 8892, the plugin mapped, activated
  by an `afterStart` lifecycle script, since wp-env does not activate a
  mapped plugin); `npm run test:start` / `test:stop`; `wpCli()` defaults to
  the `test` environment (the development one is never the default);
  the CI integration job starts and version-checks the test environment
  (`wp-env run --config`); `.gitattributes` leaves the new file out of the
  zip; `README.md` lists the three environments.
- Measured: `wp-env run` accepts `--config`; the test environment's
  project is `wp-env-c2pa_verifier_wp-test-<hash>`; without the lifecycle
  script the plugin was `inactive` there, with it `active`. Integration 88
  passed on the test environment (107 s); Maurice's environment counted
  2 114 attachments and 5 entries before and after the run.
  `composer check` green. Also: CI run 36231049596 (SPEC-007, pushed) was
  green on every job.
- Decided by Maurice: move the integration tests. Not pushed.

## 2026-09-26 — Pushed; a tie in the sort order fixed; dev environment cleaned

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: push the integration-environment change, and clean Maurice's
  development environment.
- Measured: CI run 36232610171 on `a351197`: `check` and `release` green,
  integration green on PHP 8.4 but **red** on 8.3 and 8.5, each on SPEC-007
  AC4 "orders ascending when the order is not asc or desc". Cause
  (reasoned, then confirmed): the image without an entry and the PDF share
  a state and were made in the same second, so they tie on `post_date` and
  MySQL may order them either way between two queries; it had passed
  locally and in the previous CI run by chance.
- Produced: the ORDER BY ends with `ID DESC`; AC2 now asserts the tie's
  order (the PDF, made last, first); SPEC-007 amendment 1 records it.
  Without `ID DESC`, AC2 is **red**; with it, the SPEC-007 tests passed
  three runs in a row; `composer check` green.
- Cleaned, at Maurice's request: 2 109 test attachments deleted from the
  development environment with their files; the five examples (IDs
  12926–12930) kept; posts, pages and options untouched; no orphaned meta
  left.
- Decided by Maurice: push; clean the development environment. This
  commit is not pushed yet.

## 2026-09-26 — SPEC-008 drafted (WP-CLI re-check)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: start the WP-CLI command to check existing images again.
- Measured: CI run 36233188792 on `e359787` green on every job. WP-CLI
  2.12.0 in wp-env; for the Pixel photo in the development environment
  `get_attached_file()` is the `-scaled` copy and
  `wp_get_original_image_path()` the original; checks take 0–56 ms; with
  `Checker` alone (no trust settings) the Pixel photo is `Invalid` and the
  OpenAI image `Valid`, so a re-check must take the upload's path.
- Produced: `specs/SPEC-008-wp-cli-recheck.md` (status `draft`): one
  shared check-and-store path, `wp provemark-c2pa check` with an explicit
  selection, `--dry-run`, table/JSON output; eight criteria (three error
  paths); one non-blocking open question (the command name).
- Decided by Maurice: images always chosen explicitly; a `--dry-run`; a
  table and a summary. Not pushed.

## 2026-09-26 — SPEC-008 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-008 approved with the proposed command name.
- Produced: SPEC-008 status `approved`.
- Measured: nothing.
- Decided by Maurice: SPEC-008 approved, `wp provemark-c2pa check`. Not
  pushed.

## 2026-09-26 — SPEC-008 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build the approved SPEC-008.
- Produced: `UploadHook::checkAndStore()` (the one check-and-store path,
  used by the upload hook with `get_attached_file()` and by the command
  with `wp_get_original_image_path()`); `src/RecheckCommand.php`
  (`wp provemark-c2pa check`: IDs / `--all` / `--unchecked` /
  `--state=`, `--dry-run`, table + summary or `--format=json`, a progress
  bar over 20 images, pages of 500 fetched before checking); registration
  only under WP-CLI, inside a function so the plugin adds no global
  variable; `tests/Integration/RecheckTest.php`; `wp-cli/wp-cli` 2.12.0
  under `require-dev` for PHPStan (`php-stubs/wp-cli-stubs` requires
  WordPress stubs up to 6.x and conflicts with 7.1), its `utils.php` in
  PHPStan's `scanFiles`; PHPStan's memory limit raised to 1 GB (it crashed
  at 512 MB reading WP-CLI). Traceability filled; status stays `approved`.
- Measured: before the code all ten SPEC-008 tests **red**. After:
  integration 98 passed, `composer check` green. Mutations: the command
  using `get_attached_file()` turned AC2 **red**; ignoring `--dry-run`
  turned AC7 **red**; both restored. Test bugs found and fixed: `--all`
  ran before `--unchecked` and left nothing unchecked; `?? 'x'` turned a
  real `null` into `'x'`. Plugin Check on the build flagged the two
  `meta_query` uses as possibly slow: annotated (on demand, in WP-CLI, in
  pages).
- Decided by Maurice: SPEC-008 approved earlier. Not pushed.

## 2026-09-26 — SPEC-008 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-008 implemented and push.
- Produced: SPEC-008 status `implemented`.
- Measured: locally before this commit: `composer check` green (unit 38),
  integration 98 passed, release 6 passed; in the development environment
  `wp provemark-c2pa check --all --dry-run` listed the five examples and
  changed nothing, and the command without a selection exited 1. The CI
  result of the push goes in the next entry.
- Decided by Maurice: SPEC-008 implemented; push.

## 2026-09-26 — Faster integration suite (1)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: make the integration suite faster.
- Measured: CI run 36241861862 (SPEC-008, pushed) green on every job.
  Integration job on PHP 8.3 there: `npm run test:start` 108 s, `composer
  test:integration` 190 s. Locally: 134 s over 98 tests; RecheckTest AC3
  took 17 s because `--all` checked the 732 attachments the test
  environment had accumulated over local runs; the twelve SortFilterTest
  cases took 2.4–2.8 s each, building eight attachments with eight WP-CLI
  calls (each one boots WordPress).
- Produced: `sevenGroups()` builds its eight attachments in one request;
  every integration test file starts from an empty test environment
  (`emptyTestEnvironment()` in a `beforeAll` for `tests/Integration`:
  attachments, their files, the plugin's meta and options; the test
  environment only, never the development one).
- Measured after: 98 passed in 101 s and 104 s on two local runs in a row
  (sum of test times 102 s); AC3 2.7 s; the slowest test 5.2 s (AC6, 1 200
  attachments); 67 of 98 tests under a second; 15 attachments left after a
  run. `composer check` green. CI not measured yet (not pushed).
- Decided by Maurice: make the suite faster.

## 2026-09-26 — Faster suite in CI; wp-env start measured; no Docker cache

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: push the faster suite; then try caching Docker images in CI.
- Measured: CI run 36247535962 green; integration tests 137 / 170 / 177 s
  (PHP 8.3 / 8.4 / 8.5, from 190 s on 8.3), jobs 280–300 s (from
  303–335 s), `test:start` still 94–111 s. On a temporary branch with
  `--debug`, see `notes/ci-wp-env-start.md`: 52 of about 114 s go to
  building wp-env's images, which a restored image cache would not skip.
- Produced: `notes/ci-wp-env-start.md`. The branch `ci-measure-wp-env`
  was deleted locally and on GitHub at Maurice's request.
- Decided by Maurice: no Docker cache; start on prefixing the bundled
  verifier's namespace.

## 2026-09-26 — SPEC-009 drafted (prefix the bundled verifier)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: start on prefixing the bundled verifier's namespace.
- Measured, in a scratch copy of the build: the Composer-installed
  Strauss 0.30.0 could not run inside the build folder (its bin script
  loads the plugin's `vendor/autoload.php` first); the release's
  `strauss.phar` (11.6 MB, SHA-256 08c1a8e5…c38c66c96) moved the verifier
  to `vendor-prefixed/` under `Provemark\C2paCheck\Vendor\`, rewrote the
  `use` lines in `src/`, and wired its autoloader into
  `vendor/autoload.php`; afterwards the original class did not exist, the
  prefixed one did, `InstalledVersions` still gave `v0.2.3`, and a check of
  `fixture-signed.jpg` gave `Valid`.
- Produced: `specs/SPEC-009-prefix-bundled-verifier.md` (status `draft`):
  prefixing in the build only, Strauss pinned by version and checksum,
  four criteria (two error paths, including another copy of the verifier
  loaded first), SPEC-006 amendment 2; two non-blocking open questions.
- Decided by Maurice: start with the prefix. Not pushed.

## 2026-09-26 — SPEC-009 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-009 approved with both proposals.
- Produced: SPEC-009 status `approved`.
- Measured: nothing.
- Decided by Maurice: prefix `Provemark\C2paCheck\Vendor\`; the pinned
  phar downloaded once per machine and checked. Not pushed.

## 2026-09-26 — SPEC-009 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build the approved SPEC-009.
- Produced: `extra.strauss` in `composer.json`; `tools/build.sh` fetches
  `strauss.phar` 0.30.0 once into `build/.tools/`, checks its SHA-256
  and stops on a mismatch, runs it after `composer install --no-dev`, and
  trims `vendor-prefixed/provemark/c2pa-verifier`; the release tests follow
  the move (SPEC-006 amendment 2) and gain SPEC-009 AC1, AC3 and AC4.
  Traceability filled; status stays `approved`.
- Measured: before the build change, the release tests **red** on the new
  paths and criteria; SPEC-009 AC3 red for the reason the spec gives: with
  a must-use plugin defining the unprefixed `Verifier` (whose `verify()`
  throws), the plugin's upload was `error` instead of `Valid`. A first
  build still shipped `vendor/provemark/`: the build archives HEAD, where
  `extra.strauss` was not yet committed; committed first, then rebuilt.
  After: release 9 passed (collision case `Valid`; a fake phar stops the
  build with "SHA-256" and no zip), `composer check` green, the WPCS
  baseline unchanged.
- Decided by Maurice: SPEC-009 approved earlier. Not pushed.

## 2026-09-26 — SPEC-009 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-009 implemented and push.
- Produced: SPEC-009 status `implemented`.
- Measured: locally before this commit: `composer check` green, release 9
  passed. The CI result (the release job downloads Strauss on a runner
  for the first time) goes in the next entry.
- Decided by Maurice: SPEC-009 implemented; push.

## 2026-09-26 — Stale lock hash fixed; validate in composer check

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: (Maurice) `composer check` fails in CI.
- Measured: CI run 36249516135 on `582ea99`: integration and release green
  (the release job downloaded Strauss on a runner and passed), but the
  `composer check` jobs **red** at `composer validate --strict`: "The lock
  file is not up to date with the latest changes in composer.json". The
  `extra.strauss` block had been added to `composer.json` by hand without
  refreshing the lock's content hash; locally only `composer check` ran,
  which did not include `validate`.
- Produced: `composer update --lock` (only the `content-hash` line of
  `composer.lock` changes, no package versions); `composer check` now
  starts with `composer validate --strict`, as CI does. `composer check`
  green locally.
- Decided by Maurice: fix it. Not pushed yet.

## 2026-09-26 — Update URI: false

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: add the `Update URI` header, so a plugin that someone else
  registers as `provemark-c2pa-check` on wordpress.org can never be
  offered as an update to this one.
- Measured: CI run 36249900369 on `f9fdc8c` green on every job. Read in
  core (`wp-includes/update.php`): every plugin is still sent to
  api.wordpress.org; the WordPress 5.8 dev note (make.wordpress.org/core,
  2021-06-29) says the API then "will not return any result" for a plugin
  whose `Update URI` is not its wordpress.org URL, recommends `false` or a
  URI with a unique hostname, and says the plugin team keeps the header
  out of wordpress.org-hosted plugins. The new test was **red**
  (`UpdateURI` empty) before the header, green after. Wrong at first: a
  search of Plugin Check's source (leaving out its `vendor/`) found no
  mention of the header, but Plugin Check on the build reports it as an
  ERROR, `plugin_updater_detected`; the release test caught it.
- Produced: `Update URI: false` in the plugin header; a test in
  `tests/Integration/ActivationTest.php` that reads it through
  `get_plugin_data()`; the reason and "remove before submitting to
  wordpress.org" in `NOTES.md`.
- Decided by Maurice: add the header. The value `false` (not a GitHub URL,
  whose shared hostname other updaters hook) is the assistant's choice.
  Not pushed.
- Decided afterwards by Maurice: keep the header while the plugin is only
  on GitHub, with the release test adjusted for it. Measured then: with
  `--ignore-codes=plugin_updater_detected` Plugin Check prints nothing at
  all (not even "Checks complete", exit 0), so the test cannot see that
  the check ran; instead it runs Plugin Check unfiltered and requires
  exactly one finding, `ERROR,plugin_updater_detected`. SPEC-006
  amendment 3 records it; header and expectation go before a
  wordpress.org submission.

## 2026-09-26 — Update URI header removed again; wordpress.org-ready

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: (Maurice) why generate a header that wordpress.org does not
  allow; then: remove it and stay wordpress.org-ready.
- Answered: WordPress core allows the header (it exists for plugins
  outside wordpress.org); wordpress.org's directory does not. The
  assistant proposed it for the GitHub-only situation, but should have put
  its conflict with decision 2 ("built as if for wordpress.org") to
  Maurice before adding it, and had wrongly concluded that Plugin Check
  ignores it. With the repository private and no release, the risk it
  guards against has no users to affect yet.
- Produced: the header, its integration test and SPEC-006 amendment 3
  removed (amendment 3 marked withdrawn); the release test's AC3 back to
  "no errors or warnings, Checks complete"; `NOTES.md` keeps what was
  found (core behaviour, the 5.8 dev note, Plugin Check's
  `plugin_updater_detected`) for when a release outside wordpress.org is
  decided. `composer check` green. The two earlier commits stay in the
  history, unpushed until now.
- Decided by Maurice: remove the header; stay wordpress.org-ready.

## 2026-09-27 — SPEC-010 drafted (privacy policy text)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: start on the privacy text; after asking what it is for, Maurice
  chose the suggested text only (no exporter or eraser).
- Measured: CI run 36258905640 on `61dd988` green on every job. Read in
  core 7.1.2: `wp_add_privacy_policy_content()` works only from
  `admin_init` in the admin (else `_doing_it_wrong`), and
  `privacy-policy-tutorial` marks guidance left out of the copied text;
  core's "WordPress Media" personal-data exporter exports only the URLs of
  a user's attachments.
- Produced: `specs/SPEC-010-privacy-policy-text.md` (status `draft`): the
  text, where it is registered, a test per claim not tested elsewhere
  (including "deleted when the image is deleted"); one non-blocking open
  question (the wording).
- Decided by Maurice: the suggested text only. Not pushed.

## 2026-09-27 — SPEC-010 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-010 approved with the drafted wording.
- Produced: SPEC-010 status `approved`.
- Measured: nothing.
- Decided by Maurice: SPEC-010 approved, wording as drafted. Not pushed.

## 2026-09-27 — SPEC-010 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build the approved SPEC-010.
- Produced: `src/PrivacyPolicy.php` (registered on `admin_init`, adds the
  text only in the admin, guidance in a `privacy-policy-tutorial`
  paragraph); `tests/Integration/PrivacyTest.php`. Traceability filled;
  status stays `approved`.
- Measured: before the code AC1 and AC2 **red**; AC3 ("deleted when the
  image is deleted") green without any plugin code: WordPress's
  `wp_delete_attachment()` removes the entry and both index keys, so the
  claim holds. Test mistakes found and fixed: firing all of `admin_init`
  outside the admin made core's own `wp_add_privacy_policy_content()` call
  raise the notice, so AC2 calls only the plugin's callback;
  `get_suggested_policy_text()` also lists texts of earlier requests
  marked `removed`, so AC2 reads this request's
  `$wp_privacy_policy_content`. Without the `is_admin()` guard AC2 is
  **red**; restored. After: SPEC-010 3 passed, `composer check` green.
- Decided by Maurice: SPEC-010 approved earlier. Not pushed.

## 2026-09-27 — SPEC-010 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-010 implemented and push.
- Produced: SPEC-010 status `implemented`.
- Measured: locally before this commit: `composer check` green,
  integration 101 passed, release 9 passed. The CI result goes in the
  next entry.
- Decided by Maurice: SPEC-010 implemented; push.

## 2026-09-27 — A complete readme.txt

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: write the complete `readme.txt` for wordpress.org.
- Measured: CI run 36296202033 on `3f067e0` (SPEC-010) green on every job.
  Read in the plugin handbook ("How your readme.txt works", markdown
  version): 1 to 5 tags, no competitors' names; a short description of at
  most 150 characters without markup; a readme over 10 KB may cause
  errors; `Stable tag` in SemVer; `Tested up to` ignores minor versions;
  `Contributors` are wordpress.org user names (none yet, so left out);
  custom sections in moderation.
- Produced: `readme.txt` rewritten (5.8 KB): what the plugin does, the
  five verdicts in words, what it does not do, installation, ten FAQs,
  three screenshot captions, the "Trust lists" section with the CC BY 4.0
  attribution, changelog and upgrade notice for 0.1.0;
  `tests/Unit/ReadmeTest.php` for the hard limits (size, tags, short
  description, `Stable tag` equal to the plugin's `Version`, required
  sections). Before the new text the test was **red** on the old readme;
  after, green; a sixth tag turns it **red** (restored).
- Reasoned, not measured: that HEIC images arrive without their Content
  Credentials (the browser converts them to JPEG, read in core's
  `upload-media.js`); that most services strip Content Credentials when
  sharing.
- Decided by Maurice: write the complete readme. Not pushed.

## 2026-09-27 — Multisite measured; SPEC-011 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: start on multisite.
- Measured: CI run 36296664497 on `d1d452d` (readme) green on every job.
  A multisite wp-env (`.wp-env.multisite.json`, port 8894, network-
  activated plugin, a second site): uploads on both sites were checked and
  stored on their own site (`Valid`, `Trusted`); the WP-CLI command worked
  with `--url`; options are per site; `uninstall_plugin()` cleaned only
  the main site (0 entries, no options there; the subsite kept 3 meta rows
  and its DigiCert option).
- Produced: `.wp-env.multisite.json` (export-ignored);
  `specs/SPEC-011-multisite.md` (status `draft`): uninstall on every site,
  a multisite test suite and CI job, the readme updated; five criteria;
  one non-blocking open question (very large networks).
- Decided by Maurice: support multisite. Not pushed.

## 2026-09-27 — SPEC-011 approved

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-011 approved with the proposal for large networks.
- Produced: SPEC-011 status `approved`.
- Measured: nothing.
- Decided by Maurice: SPEC-011 approved. Not pushed.

## 2026-09-27 — SPEC-011 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build the approved SPEC-011.
- Produced: `uninstall.php` cleans every site (`get_sites()`,
  `switch_to_blog()`), unchanged on a single site; a `Multisite` test suite
  (`tests/Multisite/MultisiteTest.php`, `composer test:multisite`) against
  `.wp-env.multisite.json` (network-activated by an `afterStart` script,
  `npm run multisite:start`), with `networkCli()`/`networkEval()`/
  `networkImport()`/`networkEntry()` helpers; a `multisite` CI job on
  PHP 8.3 that `all-green` waits for; `readme.txt` and `README.md`
  updated. Traceability filled; status stays `approved`.
- Measured: before the change only AC3 **red** (the measured gap); AC1,
  AC2, AC4 and AC5 describe behaviour that already worked. The first
  version of AC3 still failed after the fix: counting in a second request
  let the still-active plugin re-create its empty custom option on the
  main site (as in SPEC-005); uninstall and count now run in one request.
  After: 5 passed; with the multisite loop removed AC3 is **red**
  (restored); SPEC-005 tests and `composer check` green.
- Decided by Maurice: SPEC-011 approved earlier. Not pushed.

## 2026-09-27 — SPEC-011 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-011 implemented; do not push yet.
- Produced: SPEC-011 status `implemented`.
- Measured: locally before this commit: multisite 5 passed, SPEC-005 2
  passed, `composer check` green, release 9 passed. The new `multisite`
  CI job has not run yet (not pushed).
- Decided by Maurice: SPEC-011 implemented; not pushed.

## 2026-09-27 — Accessibility measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: check the accessibility of the badges (and continue while the
  SPEC-011 push ran in the background).
- Measured: see `notes/accessibility.md`: every badge 5.67–10.03:1
  (AA 4.5:1); the verdict is text, the icon `aria-hidden`; the filter
  select has a screen-reader label; the column header and cells carry
  their name; at 320 px (in an iframe, the window not resized) nothing
  overflows, in the list or in the details. Not measured: a real screen
  reader, high contrast mode.
- Produced: `notes/accessibility.md`; `tests/Unit/ContrastTest.php`,
  recomputing each badge's contrast from the CSS (a lighter blue for
  Intact turns it **red**; restored). No change to the plugin was needed.
- Decided by Maurice: push SPEC-011 in the background and continue.
  Not pushed.

## 2026-09-27 — Screenshots for wordpress.org

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: prepare the screenshots.
- Produced: `.wordpress-org/screenshot-1.png` … `screenshot-4.png`, the
  names wordpress.org's plugin directory expects (they belong in its SVN
  `assets/`, never in the zip; `.wordpress-org` is export-ignored and in
  the release test's forbidden paths). 1–3 are the earlier screenshots,
  moved from `docs/screenshots/` (now gone; README.md points to the new
  files); 4 is new: the Media Library list filtered to "AI-generated
  (signed)", showing SPEC-007's select, taken in Chrome on the release
  environment. `readme.txt` has a fourth caption; `tests/Unit/ReadmeTest.php`
  checks that captions and files match (without `screenshot-4.png` it is
  **red**; restored).
- Measured: the five examples in the release environment had been checked
  before SPEC-007 and had no index ("before" empty in
  `wp provemark-c2pa check 13 14 15 16 17`), so the AI filter would have
  shown nothing until the backfill ran; re-checked, the filter showed the
  OpenAI image. The release environment held 58 attachments left by the
  release tests (that suite does not clean up); deleted, the five kept.
  `composer check` green (41 unit tests).
- Decided by Maurice: the screenshots first. Not pushed.

## 2026-09-27 — Icon and banner proposed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: propose an icon and a banner for wordpress.org; then (Maurice,
  on the first version) "text runs out of the boxes" and "a more modern
  typeface".
- Measured: CI run for the screenshot commit green on every job. No logo
  or brand files exist in the projects; the verifier's demo site uses a
  dark background (`#0b0c0e`, `#131519`), accent `#2dd4bf`, and green,
  amber and red status colours. No SVG renderer is installed; headless
  Chrome writes a screenshot but does not exit, so the script waits for
  the file and stops it.
- Produced: `.wordpress-org/source/icon.svg` (an image frame with a
  turquoise check seal; not the C2PA "cr" mark, whose use has its own
  rules), `.wordpress-org/source/banner.html` (HTML/CSS so the badges size
  to their text; system-ui, i.e. SF Pro on macOS, with Inter and Helvetica
  as fallbacks), `.wordpress-org/source/render.sh`, and the rendered
  `icon-128x128.png`, `icon-256x256.png`, `banner-772x250.png`,
  `banner-1544x500.png`. The first banner was an SVG with hand-measured
  badge widths, which let text run out of its boxes.
- Found after the first commit: `banner-772x250.png` was 2 KB, a broken
  image. The first, hung render job (killed only by name pattern later)
  had kept running and overwrote it with the deleted SVG banner; stopped,
  all four re-rendered and each looked at. Amended into the same commit.
- Decided by Maurice: a proposal; not yet accepted. Not pushed.

## 2026-09-27 — Release tests remove their uploads

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: make the release tests clean up their uploads.
- Measured: before, every `composer test:release` left its attachments in
  the release environment (58 had piled up). Now `releaseImport()` records
  each attachment ID and an `afterAll` in `ReleaseTest.php` deletes those,
  files included (`wp_delete_attachment( $id, true )`). Two runs: 5
  attachments before, 5 after, 9 tests green; `composer check` green. The
  first version (a static inside a function) failed PHPStan (`return.type`);
  a small class with a typed property fixed it.
- Reasoned: only what the run uploaded is removed, not everything, so the
  five screenshot examples in that environment stay. An upload in a test
  that fails half-way is still removed, as `afterAll` runs regardless; an
  interrupted run (Ctrl-C) can still leave some behind.
- Decided by Maurice: the cleanup; the choice to remove only the run's own
  uploads was mine. Not pushed.

## 2026-09-27 — Licences of the bundled trust files settled

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: work out whether the bundled trust lists' licence stands in the
  way of wordpress.org (an open item in `NOTES.md`).
- Measured: guideline 1 of wordpress.org's Detailed Plugin Guidelines
  (GPL or GPL-compatible for all code, data and images); the licence of
  `c2pa-org/conformance-public` via the GitHub API (`CC-BY-4.0`); gnu.org's
  licence list (CC BY 4.0 compatible with all GPL versions); the DigiCert
  root's SHA-256 fingerprint equal to the one in WordPress 7.1.2's
  `wp-includes/certificates/ca-bundle.crt`.
- Produced: the finding under Measured in `NOTES.md` (the open item marked
  resolved) and one sentence in `trust/README.md` on the DigiCert root.
  Documentation only.
- Reasoned: the wordpress.org reviewer decides; nothing found conflicts.
- Decided by Maurice: the proposal as given. Not pushed.

## 2026-09-27 — The verifier's command-line tool no longer ships (SPEC-006 amendment 4)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: look at the 641 WPCS findings in the shipped verifier; then
  (Maurice) step A: stop shipping what the plugin does not use.
- Measured: the findings per sniff and file: 608 `ExceptionNotEscaped`
  (exception messages, in 29 files), 13 in `src/Cli/Command.php`, 20
  elsewhere (`fread` on the image stream, `base64` for PEM/DER,
  `set_error_handler` around OpenSSL, `json_encode`). No reference to
  `Cli` outside `src/Cli/`. A scratch build that removes `src/Cli/` after
  `composer install` and regenerates the autoloader before Strauss: no
  autoload file mentions `Cli`, `fixture-signed.jpg` still `Valid`.
- Tests first, seen red: AC1 (forbidding `src/Cli/`) failed listing
  `src/Cli/Command.php`; AC4 with the lowered baseline failed on five
  sniffs above it. After the change to `tools/build.sh`: release suite 9
  passed, `composer check` green; the zip has no `Cli` file and no
  autoload entry for it (275 KB).
- Produced: SPEC-006 amendment 4 (AC1 and AC4), `tools/build.sh`,
  `tests/Release/ReleaseTest.php`, `tests/wpcs-verifier-baseline.json`
  (628 findings in 6 sniffs).
- Reasoned: the 608 exception findings do not belong fixed in the
  verifier, a plain PHP library without `esc_html()`; the plugin escapes
  where it shows a message (`SettingsPage`, `Display::text()`). This
  replaces my earlier advice to fix them in the verifier.
- Decided by Maurice: amendment 4 approved. Not pushed.

## 2026-09-27 — Notes for a wordpress.org review

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: step B: an explanation per WPCS sniff in the shipped verifier,
  ready to paste when a reviewer asks.
- Produced: `notes/wporg-review.md` (not shipped): what is bundled and how
  it is checked, then each of the 6 sniffs in the baseline with file and
  line, and a pointer to the licence findings.
- Measured, for the claims in it: a verifier exception's message is never
  stored (`src/Checker.php` stores a fixed reason); the one message shown
  is escaped (`src/SettingsPage.php`); every `set_error_handler` is undone
  in a `finally` right after the call; no `eval` in the verifier; the
  plugin opens the original read-only (`'rb'`) and does not call the
  verifier's `toJson()`; `notes/` is export-ignored. First draft said the
  plugin calls no `json_encode` at all; it does (`TrustConfig`), so the
  wording was narrowed.
- Reasoned: whether a reviewer accepts these explanations.
- Decided by Maurice: step B. Not pushed.

## 2026-09-27 — Icon: a clearer photo

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: make the picture with the mountain and sun clearer.
- Produced: `.wordpress-org/source/icon.svg` redrawn: two filled mountains
  (the smaller one lighter, on the left) instead of a zigzag line, the sun
  top right, a larger frame that clips the scene, and a slightly smaller
  seal that covers only the foot of the big mountain. Re-rendered the two
  icons and, as the banner uses the same SVG, the two banners.
- Measured: each of the four PNGs looked at after rendering, sizes as
  wordpress.org asks (128, 256, 772×250, 1544×500). A first redraw put the
  second mountain behind the seal, leaving a grey sliver; moved left.
- Decided by Maurice: still a proposal. Not pushed.

## 2026-09-27 — Icon and banner accepted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: record that the icon and banner of `afd4b34` are accepted.
- Produced: decision 5 in `NOTES.md`.
- Decided by Maurice: icon and banner accepted. Not pushed.

## 2026-09-27 — Submission checklist

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: a checklist for submitting to wordpress.org.
- Produced: `notes/wporg-submission.md` (not shipped): before submitting,
  preparing the release, submitting, the SVN repository after approval,
  and later releases; who does each step.
- Measured: read the handbook's pages on submitting, Subversion and plugin
  assets (2026-09-27): the form URL, review within about 14 business
  days, the slug cannot change, SVN layout and release steps, the separate
  SVN password, asset names and size limits; our asset files all under
  250 KB.
- Reasoned (marked so in the note): the expected slug, a possible
  trademark question about "C2PA", changing only `Tested up to` without a
  release.
- Decided by Maurice: the checklist. Not pushed.

## 2026-09-27 — Review fixes (SPEC-012)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: read the whole plugin as a wordpress.org reviewer; then (Maurice)
  SPEC-012 for what to fix.
- Measured before: the custom trust settings (autoload off) were read on
  every request outside the admin, as `registerSettings()` ran on `init`;
  direct requests to three files in `src/` gave HTTP 200 and an empty
  body.
- Tests first, seen red: AC1 (option cached, registered on `init`), AC2
  (no callback on `admin_init`), AC3 (no guard in any of the 11 files);
  AC4 green before and after, as a guard. Two test mistakes fixed on the
  way: AC3 counted 11 tokens instead of 12; `setOption()` used
  `update_option()`, which stores nothing for `false` on a missing option
  once the settings are not registered in WP-CLI, so it now deletes and
  adds.
- Found by AC2: saving custom settings turned their autoload from `off`
  to `auto` (autoloaded), a SPEC-004 defect: WordPress re-adds an option
  whose value equals its registered default. Fixed by registering no
  default for that option; measured through `options.php` as an
  administrator: autoload stays `off`. Recorded in `NOTES.md`.
- Produced: `SettingsPage` on `admin_init` without the registered default,
  the guard in every file in `src/`, `ABSPATH` for unit tests in
  `tests/Pest.php`, `tests/Integration/ReviewFixesTest.php`,
  `tests/Unit/DirectAccessTest.php`, SPEC-004 AC5's test registering
  through `admin_init`, the points left as they are in
  `notes/wporg-review.md`.
- After: `composer check` 52 passed, integration 104, multisite 5,
  release 9 (the release suite again after the commit, as it builds from
  `HEAD`).
- Decided by Maurice: SPEC-012 approved. Not pushed.

## 2026-09-27 — SPEC-012 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-012 implemented and push.
- Produced: the status line; Traceability was filled in `03269e1`.
- Decided by Maurice: SPEC-012 implemented; push.

## 2026-09-27 — Two open points from the verifier review

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: record the plugin's two points from the review of the bundled
  verifier in `NOTES.md`.
- Produced: "Open, each for a later spec" in `NOTES.md`: refuse the legacy
  trust format in custom settings; keep a check that dies from breaking the
  upload. Plus what to do when a fixed verifier is released.
- Measured (in the verifier review): the legacy-format `Trusted` case, a
  4 MB JSON assertion exhausting 256 MB, a minute-long check. Reasoned:
  the effect on the upload, from the order in `media_handle_upload()`; not
  yet measured with such a file.
- Decided by Maurice: record both. Not pushed.

## 2026-09-27 — The bundled verifier to v0.2.4

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "werk de plugin bij naar 0.2.4"; after the review of the new WPCS
  findings, "akkoord, baseline 616 gereviewd, en markeer punt 1 als
  vervallen".
- Produced: `composer.json` requires `provemark/c2pa-verifier` `^0.2.4`
  (was `^0.2.3`), `composer.lock` at v0.2.4 (`7740353`);
  `tests/wpcs-verifier-baseline.json` (`ExceptionNotEscaped` 616, verifier
  v0.2.4); SPEC-006 amendment 5; `notes/wporg-review.md` (counts and
  the line numbers in `Manifest/ManifestStore.php`); `NOTES.md` (open
  point 1 lapsed, the upgrade step done).
- Measured: `composer check` (52 passed); `composer test:integration`
  (104 passed) with `wp eval` showing `v0.2.4` inside wp-env;
  `composer test:multisite` (5 passed); `composer test:release` first 8
  passed and AC4 failed (`ExceptionNotEscaped: 616 (baseline 608)`), then,
  after the reviewed baseline, 9 passed. The eight findings were located
  by running the sniff over the verifier's `src/` at `v0.2.3` and
  `v0.2.4`: all in `Manifest/Manifest.php`, lines 325 and 335.
- Decided by Maurice: baseline 616 reviewed and accepted; open point 1
  lapsed. Not pushed.

## 2026-09-27 — The check runs in the background (SPEC-013)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: open point 2, a check that dies must not break the upload; then
  (Maurice) option B, WP-Cron, with the label "Check pending".
- Measured before: with a must-use plugin that exhausts memory during the
  check, a REST upload answered HTTP 200 with a fatal error in the body,
  `async-upload.php` HTTP 500; the attachment kept its file but got no
  metadata and no image sizes; the entry was `error` / `interrupted`. In
  the REST route the check ran under a 128 MB limit.
- Tests first, seen red: SPEC-013 AC1–AC8 (AC1: the upload stored an
  entry; AC3: HTTP 200 instead of 201), and SPEC-001 AC7/AC8 once they
  called the new handler.
- Produced: `UploadHook` (marker and one WP-Cron event on upload;
  `runScheduled()` with the admin memory limit on the original file, not
  `-scaled`; `checkAndStore()` clears the marker), "Check pending" in
  `Display` and `MediaScreens`, the filter option in `MediaSort`, the badge
  colour, `uninstall.php`, the readme (background check, an FAQ on
  "Check pending" and `DISABLE_WP_CRON`), SPEC-001 amendment 3, SPEC-007
  amendment 2, `NOTES.md` point 2 resolved. Test helpers: imports run the
  due check, as WP-Cron would; HTTP uploads through REST and
  `async-upload.php`; a must-use plugin for a check that dies.
- Test mistakes on the way: `attachmentWithEntry()` and `sevenGroups()`
  made JPEG attachments that now got a marker and an event, so they clear
  both; AC3 needs two cron runs, as a check that dies ends its cron
  request; AC4 first called `wp-cron.php` without the lock key and nothing
  ran (not explained), now it calls it as `spawn_cron()` does; AC1 holds
  WP-Cron with a fresh lock, as any request, WP-CLI included, spawns it;
  SPEC-007 AC6 made its "new unindexed entry" by an upload, now it stores
  one.
- Measured after: the result about 2 s after an upload starts, when a page
  load follows (three runs); `composer check` 52 passed, integration 112,
  multisite 6; the release suite after the commit (it builds from HEAD).
- Decided by Maurice: SPEC-013 approved, option B, "Check pending". Not
  pushed.

## 2026-09-27 — SPEC-013 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-013 implemented and push.
- Produced: the status line; Traceability was filled in `e05b32f`.
- Decided by Maurice: SPEC-013 implemented; push.

## 2026-09-27 — SPEC-013 amendment 1, from a review of its code

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: a short review of the new code; then (Maurice) the four fixes
  as amendment 1.
- Measured: the path chosen at check time can be `-scaled`: core 7.1.2's
  `_wp_image_meta_replace_original()` switches the attached file before
  the metadata names the original; reproducing that state made the Pixel
  10 photo `none`. The test environment's `max_execution_time` is 0, so
  the batch time limit (a late check dying as `interrupted`) was reasoned,
  then reproduced with a must-use plugin (limit 3 s, two checks of 2 s
  CPU).
- Tests first, seen red: AC9 (`none` instead of `Trusted`), AC10 (the
  second check not `Valid`), AC11 (the event left), AC12 ("Check pending"
  on a two-hour marker).
- First built with `set_time_limit()` per check: Plugin Check 2.1.0 warned
  (`Squiz.PHP.DiscouragedFunctions.Discouraged`), so the release suite was
  red, and hosts can disable the function. Changed (Maurice) to deferral:
  past half the host's limit a check waits for the next cron request.
  AC10 now also asks that it waits; red on the `set_time_limit()` version,
  green on the deferral.
- Produced: the event carries the original's path relative to the
  uploads folder, used only when it resolves inside it; a check deferred
  to the next cron request past half the host's limit (`timer_float()`),
  never with no limit; `checkAndStore()`
  removes a scheduled check of that attachment; `$now` defaults to
  `time()`. Test helpers match events on their first argument.
- After: `composer check` 52 passed, integration 116, multisite 6; CI of
  `91b41d2` green on every job, the HTTP upload tests included.
- Decided by Maurice: amendment 1 approved; deferral instead of
  `set_time_limit()`. Not pushed.

## 2026-09-27 — Contributors, and step 2 of the submission checklist

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: Maurice's wordpress.org username is `mauricevanloon`.
- Produced: `Contributors: mauricevanloon` in `readme.txt`; `NOTES.md` and
  the checklist's ticks.
- Measured: `profiles.wordpress.org/mauricevanloon/` HTTP 200; the latest
  WordPress 7.1.2 (api.wordpress.org), so `Tested up to: 7.1` stands;
  every suite after the commit (release suite and Plugin Check on the
  zip included).
- Not done: the online readme validator (it sends the readme to
  wordpress.org; asked first).
- Decided by Maurice: the username. Not pushed.

## 2026-09-27 — The readme validator

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: run wordpress.org's readme validator.
- Measured: the readme of `8083358`, pasted into the validator in Chrome
  and submitted with its own button (a plain POST with `curl` returned
  the page without a result): no errors, no warnings; notes only, "The
  following tags are not widely used: c2pa, provenance" and "No donate
  link was found".
- Produced: the tick in `notes/wporg-submission.md`.
- Decided by Maurice: run the validator. Not pushed.

## 2026-09-27 — One readme sentence

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: fix "the checks run when the site's own cron job runs it" in the
  FAQ on "Check pending".
- Produced: "the checks run with the site's own cron job".
- Measured: `composer check` (the readme test) before the commit.
- Decided by Maurice: the wording; push.

## 2026-09-27 — A verdict belongs to one file (SPEC-014)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: a thorough final review before submission (three review agents:
  security, wordpress.org guidelines, behaviour); then (Maurice) four
  specs, SPEC-014 first.
- Measured before: an image rotated in WordPress's editor kept its `Valid`
  while its file had no credential any more (a re-check gave `none`); an
  edit before the background check made the check read the uploaded file.
  Read in core 7.1.2: `wp_save_image()` and `wp_restore_image()` call
  `update_attached_file()` before `wp_update_attachment_metadata()`.
- Tests first, seen red: AC1–AC7 (AC1: the old entry stayed; AC4: no
  "Changed since its check"; AC5: no `file` recorded).
- Produced: the file to check kept in `_provemark_c2pa_source` (no longer
  in the event's arguments), updated in the `wp_update_attachment_metadata`
  filter; a checked image whose original changes is checked again; the
  entry records `file`, `size`, `modified`; the display shows "Changed
  since its check" (no verdict, signer or AI label) when they no longer
  match; the plugin's own relative-path helper replaces core's private
  `_wp_relative_upload_path()`; uninstall, badge colour, readme FAQ.
  `stable()` in the tests leaves the three new fields out, as the verifier
  CLI does not produce them.
- After: SPEC-014 7 passed; `composer check` 52, integration 123,
  multisite 6; the release suite after the commit.
- Decided by Maurice: SPEC-014 approved. Not pushed.

## 2026-09-27 — SPEC-014 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-014 implemented and push.
- Produced: the status line; Traceability was filled in `775790a`.
- Decided by Maurice: SPEC-014 implemented; push.

## 2026-09-27 — Robustness fixes from the final review (SPEC-015)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: SPEC-015, the second of four specs from the final review.
- Measured before: a GIF's bytes gave `none` ("No Content Credentials"),
  though the verifier reported `general.error`, unsupported file type;
  `Display::text('Reuters&#x202E;gnp.exe')` returned the entity unchanged;
  a PDF's column said "Not checked"; the verifier's version sits in the
  plugin's own `vendor/composer/installed.php` (repository and zip).
- Tests first, seen red: AC1–AC11 except AC6, which was green: without
  arguments `do_action()` passes `''`, so the reviewed fatal error did not
  exist; with `null` it did, and the test covers both.
- Produced: `Outcome` (`error` / `unsupported` or `unreadable` when the
  verifier failed without a manifest; `bounded()`: 256 characters per
  text, 50 codes plus `codes_omitted`); `Checker::version()` from
  `installed.php`; `htmlspecialchars()` in `Display::text()`; "and N more";
  nothing shown or filtered for other formats; a PHP 8.3 guard in the main
  file (`version_compare()`, as PHPStan calls `PHP_VERSION_ID < 80300`
  always false); optional `renderSelect()` parameters; a deactivation hook
  (every site when network-deactivated); no rows for an attachment deleted
  during its check; `wp_raise_memory_limit()` in the command; the index
  backfill removed; SPEC-007 amendment 3.
- Changed while building: `wp_json_encode()` in `TrustConfig` broke 21
  integration and 2 unit tests, as the tests build the CLI's settings with
  that class outside WordPress; `json_encode()` stays there with a
  reasoned `phpcs:ignore`, and AC11 says so. AC10's test lowers the limit
  in WP-CLI's `before_invoke`, as WP-CLI resets `--exec` and
  `plugins_loaded` settings to -1.
- After: `composer check` 55, integration 131, multisite 7; the release
  suite after the commit.
- Decided by Maurice: SPEC-015 approved. Not pushed.

## 2026-09-27 — SPEC-015 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-015 implemented and push.
- Produced: the status line; Traceability was filled in `e755bd9`.
- Decided by Maurice: SPEC-015 implemented; push.

## 2026-09-27 — Packaging for review (SPEC-016)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: SPEC-016, the third of four specs from the final review.
- Measured before, in the zip of `3b29bea`: Strauss's
  `vendor/composer/autoload_aliases.php` writes PHP into the plugin folder
  and includes it, and nothing loads it (`vendor/autoload.php`,
  `autoload_real.php`, `autoload_static.php` do not name it); `README.md`
  said "not released yet" and linked to folders that do not ship.
- Tests first, seen red: SPEC-016 AC1–AC4, and SPEC-006 AC1 once
  `README.md` moved to what must not ship.
- Produced: `tools/build.sh` removes the alias autoloader; `README.md`
  export-ignored (SPEC-006 amendment 6); `readme.txt` without the Upgrade
  Notice and with a sentence on the AI claim of an untrusted signer;
  `notes/wporg-review.md` on the `.pem` files, the slug and the callbacks.
  AC3's test joins the readme's lines first ("Intact: signer" wraps).
- After: `composer check` 57; the release suite after the commit.
- Decided by Maurice: SPEC-016 approved. Not pushed.

## 2026-09-27 — SPEC-016 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-016 implemented and push.
- Produced: the status line; Traceability was filled in `4afb31e`.
- Decided by Maurice: SPEC-016 implemented; push.

## 2026-09-27 — One queue for the background checks (SPEC-017)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: SPEC-017, the last of four specs from the final review.
- Tests first, seen red: AC1–AC7 (AC7 first red on `__()` too, as the
  test did not yet exclude core's translation functions; then on
  `_get_cron_array` alone).
- Produced: one event without arguments; `runQueue()` schedules a safety
  run 60 s ahead, checks up to 20 pending images oldest first while half
  of the time limit is left, and schedules itself again only while images
  are pending; `scheduleQueue()`; "Check pending" and its filter count any
  marker while the queue is scheduled; `unscheduleCheck()` and
  `_get_cron_array()` removed. Test helpers: one queue run per call,
  counting cleared markers; SPEC-013 amendment 2.
- Found while building: scheduling the queue only when none was scheduled
  let a new upload wait up to a minute behind a safety run; a later run is
  now brought forward. `get_posts()`'s stub types `post_mime_type` as a
  string, so the types go comma-separated. Plugin Check reported an
  explicit `'suppress_filters' => true` as an ERROR
  (`WordPressVIPMinimum.Performance.WPQueryParams`); `get_posts()` sets it
  by default, so the line went and the query is the same.
- After: `composer check` 58, integration 136, multisite 7; the release
  suite after the commit.
- Decided by Maurice: SPEC-017 approved. Not pushed.

## 2026-09-27 — SPEC-017 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-017 implemented and push.
- Produced: the status line; Traceability was filled in `e7eaf0d`.
- Decided by Maurice: SPEC-017 implemented; push.

## 2026-09-27 — Fixes from the review of SPEC-014 to SPEC-017 (SPEC-018)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: rebuild the final zip, check the screenshots, and a short review
  of the code added since `3b29bea` (two review agents); then (Maurice)
  SPEC-018, with decision A: a verdict describes the file visitors see.
- Measured: the zip of `4dc346a` (release suite green; the screenshots
  still true, no PDF rows). The review: a symlinked uploads folder made
  every verdict "Changed since its check" and every metadata save re-check
  (reproduced by the reviewer, confirmed in the code); an edited scaled
  image kept `Trusted` (reproduced by the reviewer); a short invalid UTF-8
  text was not stored; the main file used PHP 8.1 syntax before its PHP
  guard.
- Tests first, seen red: AC1–AC9 (AC1 an absolute path; AC3 the old
  result stored; AC4 five checks for three images; AC5 none checked).
- Produced: `UploadHook::shownFile()` / `fileToCheck()`, one rule for
  which file a verdict describes, used by the filter, the display, the
  queue and the command; `relativeToUploads()` compares as given and
  resolved; `checkAndStore()` keeps nothing when the file changed during
  the check; the queue claims an image by deleting its marker and checks
  at least one per run; `mb_scrub()` in `Outcome::bounded()`;
  `[UploadHook::class, 'deactivate']`; notices for `activate_plugins`
  only; a reason on every `phpcs:ignore`; a FAQ sentence on migrations
  and external storage.
- After: `composer check` 62, integration 141, multisite 7; the release
  suite after the commit.
- Decided by Maurice: SPEC-018 approved, option A. Not pushed.

## 2026-09-27 — SPEC-018 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark SPEC-018 implemented and push.
- Produced: the status line; Traceability was filled in `5cc7392`.
- Decided by Maurice: SPEC-018 implemented; push.

## 2026-09-27 — SPEC-018 amendment 1, from a last review of its change

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: a last short review of SPEC-018's change (one review agent);
  then (Maurice) amendment 1.
- Measured (by the reviewer, confirmed in the code): with
  `image_editor_output_format` mapping JPEG to WebP, WordPress's copy is
  `name-scaled.webp` while `original_image` is `name.jpg`; `shownFile()`
  compared whole names and the queue checked the copy: `none` for a photo
  that is `Valid` otherwise, a regression of SPEC-018. Reasoned: an
  attachment deleted as its check starts could leave rows, as the new
  early return came before the deleted-post check.
- Tests first, seen red: AC10 (`none` instead of `Trusted`, copy
  `-scaled.webp`), AC11 (2 rows left).
- Produced: `shownFile()` compares names without their extension; the
  deleted-post check moved before the changed-file return.
- After: SPEC-018 11 passed; `composer check` 62, integration 143,
  multisite 7; the release suite after the commit.
- CI of `da84e45` failed once, not green as this entry first said: SPEC-017
  AC4's test compared state counts with `toBe()`, which also compares key
  order, and which image dies first depends on markers set in the same
  second. The counts were right (1 `error`, 2 still pending). The test now
  sorts them first; the plugin is unchanged by it.
- Decided by Maurice: amendment 1 approved. Not pushed.

## 2026-09-27 — The submission overview, and the zip to submit

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the final zip after a green CI; the overview for wordpress.org's
  submission form; record both.
- Measured: CI of `d938e6c` green on every job; the zip built from it,
  release suite green (Plugin Check clean), 279,526 bytes, SHA-256
  `aa393b53…7a57b7d6`, version 0.1.0, verifier v0.2.4.
- Produced: the overview text and the zip's hash in
  `notes/wporg-submission.md`.
- Decided by Maurice: record it and push. Submission is his.

## 2026-09-27 — Two open points recorded

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: whether the plugin still has problems; then record two of the
  risks named in `NOTES.md`.
- Produced: open points 3 (media offloaded right after upload: the
  background check finds no file) and 4 (the lower verifier findings of
  its step 157, still open in v0.2.4). Both reasoned, not measured.
- Decided by Maurice: record them. Not pushed.

## 2026-09-27 — The submission form as it is

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: help fill in wordpress.org's submission form; then correct the
  checklist.
- Measured: the form, read in Chrome while logged in (nothing filled in,
  nothing ticked, nothing uploaded): eight confirmations, each a statement
  by the account owner, and a zip upload of at most 10 MB; no overview
  field; 185 plugins awaiting a first review, "1 and 10 days"; ownership
  of a brand name is verified through the account's e-mail address, which
  is not on a Provemark domain.
- Produced: `notes/wporg-submission.md` corrected (the form's contents,
  the review time, the overview kept for later); the ownership decision.
- Decided by Maurice: option B, submit as is and show the GitHub
  organisation if asked. The confirmations and the submission are his.
  Not pushed.

## 2026-09-27 — Submitted to wordpress.org

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: Maurice submitted the plugin; record it.
- Measured: the zip in `build/` still had the SHA-256 recorded for the
  submission (`aa393b53…7a57b7d6`); a copy with the same hash kept in
  `build/submitted/` (ignored by git, not cleared by `tools/build.sh`).
- Produced: the submission ticked in `notes/wporg-submission.md`.
- Decided by Maurice: the submission (done by him). Not pushed.

## 2026-09-27 — A pre-public audit, and the README brought up to date

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: whether to make the repository public; a read-only audit first;
  then (Maurice) update the README, and fix the open verifier point in the
  verifier before going public.
- Measured over all 110 commits: no private key (five header variants), no
  assistant attribution in messages, authors or committers, no local paths
  (`/Users/…`, `/private/tmp`) now or in history, no tokens; no GitHub
  secrets, issues, pull requests or releases; the fixtures' sources and
  licences listed in `tests/Fixtures/README.md`. Found: `NOTES.md` open
  point 4 describes an unfixed verifier weakness (in history since
  `50be222`); `README.md` still said "not released yet"; every commit
  carries the maintainer's e-mail address as author (his decision).
- Produced: `README.md`: the status (submitted, awaiting review), the
  background check and which file it checks, re-checks on edits, sort and
  filter, WP-CLI, multisite, a pointer to `readme.txt`, four wp-env
  environments (it said three), how `composer build` and Strauss make the
  zip.
- Decided by Maurice: update the README; fix the verifier point there
  first. Not pushed. README.md does not ship, so the submitted zip stands.

## 2026-09-27 — The bundled verifier to v0.2.5

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the verifier's "push en release 0.2.5", including the plugin's
  update; after the review, "baseline 621 gereviewd, optie a".
- Produced: `composer.json` requires `^0.2.5`, `composer.lock` at v0.2.5
  (`0e1da23`); `tests/wpcs-verifier-baseline.json` (`ExceptionNotEscaped`
  621, verifier v0.2.5); SPEC-006 amendment 7; SPEC-015 amendment 1 and
  `bundledVerifierVersion()` in `tests/Integration/RobustnessTest.php`
  (AC2 follows `vendor/composer/installed.php`); `notes/wporg-review.md`
  (counts and line numbers); `NOTES.md` (open point 4 mostly closed, the
  upgrade step done for v0.2.5).
- Measured: `composer check` (62 passed); `composer test:multisite` (7
  passed); `composer test:integration` twice: the first run had five
  failures in `BackgroundCheckTest` and `DisplayTest` (a WebP's entry where
  a JPEG's was expected), and the second run had none of them and one
  failure, RobustnessTest AC2 on its pinned `v0.2.4`. The two files alone
  passed 38 of 38. The order dependence is not explained.
  `tests/Integration/RobustnessTest.php` after the change: 9 passed;
  `composer test:release` first 10 passed and AC4 failed
  (`ExceptionNotEscaped: 621 (baseline 616)`), then 11 passed. The five
  findings were located by running the sniff over the verifier's `src/`
  at `v0.2.4` and `v0.2.5`.
- Decided by Maurice: baseline 621 reviewed and accepted; option a for
  AC2. Not pushed.

## 2026-09-27 — A new version uploaded for review

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: Maurice uploaded the zip with verifier v0.2.5 on the submission
  page; record it.
- Measured: every suite on `3566af8` (`composer check` 62, integration
  143, multisite 7, release 11 with Plugin Check clean) and its CI green;
  the zip in `build/` still had the hash recorded, and a copy with the same
  hash is kept in `build/submitted/` next to the first submission.
- Produced: the upload recorded in `notes/wporg-submission.md`.
- Decided by Maurice: the upload (done by him). Not pushed.

## 2026-09-27 — The Provemark sites, and a Development section (SPEC-019)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: after Maurice made the repository public, mention the plugin on
  the general Provemark sites; then SPEC-019, a link to the development
  location in `readme.txt` (guideline 4).
- Produced, in the other repositories, pushed on Maurice's go: a
  c2pa-check block in the organisation profile (`provemark/.github`
  `03782d5`, and `f58156d`: c2pa-verifier's install line, as it is on
  Packagist) and a c2pa-check card on provemark.github.io (`eed7244`), both
  saying it is submitted and awaiting review. Here: SPEC-019 and a
  `== Development ==` section naming this repository, `composer build` with
  Strauss, and the verifier's repository.
- Measured: both sites live with the plugin (GitHub Pages build green);
  guideline 4's wording read again; SPEC-019 AC1 red first, then green;
  `composer check` 63; the release suite after the commit.
- Decided by Maurice: the site texts; SPEC-019 approved. Not pushed.

## 2026-09-27 — A flaky queue test, and the submission frozen

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: whether to upload the zip with SPEC-019 as well (Maurice: repeated
  uploads look odd); then fix the failing CI and freeze the submission.
- Measured: CI of `445480d` (notes only; the code of `3566af8`, which was
  green) failed on PHP 8.5 in SPEC-017 AC4, which took 62.9 s: the test
  compared the safety run (60 s after the run began) with "now". Reasoned:
  its fixed `ini_set("memory_limit", "32M")` is refused when more is in
  use, so the run filled memory until Docker stopped it. Locally the test
  now takes about 4 s (was 6 s), twice green.
- Produced: the test sets the limit 8 MB above the memory in use and
  compares the safety run with the run's start; the plugin is unchanged.
  `notes/wporg-submission.md`: the submission frozen until the reviewer
  replies; SPEC-019 waits for that reply or 0.1.1.
- Decided by Maurice: no upload of the SPEC-019 zip; the test fix. Not
  pushed.

## 2026-09-28 — Renamed to Tracefern Image Check for C2PA (SPEC-020)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: work through wordpress.org's first review; it questioned the name
  ("ProveMark" possibly someone else's brand, "C2PA" not after "for").
  Then find English name candidates without a Dutch second meaning.
- Measured: Blockchain Commons publishes "Provenance Marks" under
  `developer.blockchaincommons.com/provemark/`. About twenty coined names
  checked against the directory API (`plugin_information`,
  `query_plugins`) and a web search; most were companies already
  (Tracewell, Credwise, Rootline, Sealwise, Provenly, Heronsight).
  "tracefern": no plugin, no product; only a housing subdivision.
- Produced: the repository renamed on GitHub to
  `provemark/tracefern-image-check` (Maurice's go) and `origin` updated;
  SPEC-020; the main file `tracefern-image-check-for-c2pa.php`; slug, text
  domain, namespace `Tracefern\ImageCheck` (Strauss prefix too), prefix
  `tracefern_` for options, meta, cron event and settings group, CSS
  classes and `wp tracefern`, in code, tests, CI, build and docs; the
  naming sections in `notes/`; the banner re-rendered with the new name
  (title 64 px, one line; looked at). The verifier keeps its own name.
- Tests first, seen red: `tests/Unit/NameTest.php` (the main file missing;
  54 files with the old name), then green. After: `composer check` 65,
  integration 143, multisite 7; the release suite after the
  commit.
- Reasoned: no migration of stored data, as no version was released; not a
  legal trademark search; reserved slugs do not show in the API.
- Not yet done: the plugin's block on the organisation profile and the
  card on provemark.github.io still say "c2pa-check" (other repositories,
  Maurice's go needed); the reply to the reviewer.
- Decided by Maurice: the name Tracefern (not his own name; not "Keel…",
  which means throat in Dutch); rename the repository. Not pushed.

## 2026-09-28 — Named sanitize callbacks (SPEC-021)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the review's "Sanitization for register_setting()" point.
- Reasoned: both settings already had a sanitize callback, a closure and
  a first-class callable; the review's scanner recognises a callback by
  name.
- Tests first, seen red: SPEC-021 AC1 (neither callback named), AC2
  (`'false'` gave `true`). After: `'rest_sanitize_boolean'` and
  `[self::class, 'sanitizeCustom']`; SPEC-021, SPEC-004 and SPEC-012
  tests 20 passed; `composer check` 65.
- Decided by Maurice: the fix. Not pushed.

## 2026-09-28 — The trust notice only on its screens (SPEC-022)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the review's guideline 11 point (notices limited in scope).
- Tests first, seen red: SPEC-022 AC2 (the notice on the dashboard, the
  posts list and the plugins screen); AC1 green before and after, as a
  guard. SPEC-004 AC6's test now sets the Media Library screen.
- Produced: `trustNotice()` returns unless the screen is `upload`,
  `media`, `attachment` or the settings page; `ON_SCREEN` and
  `ON_MEDIA_LIBRARY` in `tests/Pest.php`.
- Measured: SPEC-022 and SPEC-004 tests 22 passed; `composer check` 65.
  The full suites follow with SPEC-023.
- Decided by Maurice: the notice on those screens; no dismiss button. Not
  pushed.

## 2026-09-28 — A code review as the reviewer would; the settings page renamed (SPEC-023)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: review the whole plugin for what the (pre-)reviewer may find;
  then (Maurice) "ga maar door".
- Measured (read: the main file, `uninstall.php`, all of `src/`,
  `readme.txt`, `trust/README.md`): the settings page was still "C2PA
  Check", C2PA first; the shipped `composer.json` named the package
  `provemark/…`. Nothing new on escaping, sanitizing, nonces, prefixes or
  direct access. Points left as they are, with reasons: the stylesheet on
  every admin screen (the media modal opens anywhere), no `ABSPATH` guard
  in the bundled verifier (classes only), `$_GET` without a nonce in the
  read-only list filter, `@fopen`.
- Tests first, seen red: SPEC-023 in `tests/Unit/NameTest.php` (four files
  with "C2PA Check"; the menu label; the Composer name).
- Produced: menu label "Tracefern", heading "Tracefern Image Check for
  C2PA", "Settings → Tracefern" everywhere, `composer.json` name
  `mauricevanloon/tracefern-image-check`; the release test expects the new
  heading.
- Measured after: `composer check` 66, integration 152 (SPEC-021 and
  SPEC-022 included), multisite 7; the release suite after the commit, 11 passed (Plugin Check clean),
  with the old `provemark-c2pa-check` removed from the release environment,
  where it was still active; screenshot 3 taken again in Chrome (menu
  "Tracefern", the new heading; looked at, no cursor).
- Decided by Maurice: SPEC-022, SPEC-023 and the Composer name. Not pushed.

## 2026-09-28 — Pushed; the Provemark sites follow the new name

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: push, and update the two other repositories.
- Produced, pushed on Maurice's go: the organisation profile
  (`provemark/.github` `ccae384`) and the homepage card
  (`provemark.github.io` `d483304`) name "Tracefern Image Check for C2PA"
  and link to `provemark/tracefern-image-check`; both still say it awaits
  review. This repository pushed up to `432a64b`.
- Measured: both remotes at those commits; the GitHub Pages build of
  `d483304` built, and the live homepage links to the new repository.
- Decided by Maurice: push and update both. The upload of the new zip and
  the reply to the reviewer are his.

## 2026-09-28 — A paragraph on the bundled library, ready to paste

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: whether the plugin will pass review (no: the manual review is
  still to come); then a short paragraph on the verifier's WPCS findings,
  to send only if the reviewer asks.
- Produced: that paragraph at the top of `notes/wporg-review.md`; in the
  same file, the options renamed, `tracefern_index_done` dropped (nothing
  reads it since SPEC-015), the verifier no longer called "third-party".
- Measured, for the paragraph's claims: `src/Checker.php` stores a fixed
  reason, `src/SettingsPage.php` escapes the one message it shows; the
  counts in `tests/wpcs-verifier-baseline.json` (v0.2.5).
- Decided by Maurice: prepare the paragraph. Pushed on his earlier go.

## 2026-09-28 — The corrected version uploaded, the reply sent

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: put the reply on the clipboard; then record the upload and the
  reply (both done by Maurice).
- Measured: the zip in `build/` still had the SHA-256 of `432a64b`'s build
  (`66335707…07a804af`, 290,831 bytes); CI of `432a64b` green. A copy
  kept in `build/submitted/`.
- Produced: the first review and the second upload recorded in
  `notes/wporg-submission.md`.
- Decided by Maurice: the upload and the reply (done by him). Not pushed.

## 2026-09-28 — SPEC-019 to SPEC-023 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: mark the specs in the uploaded zip implemented, note that
  SPEC-019 went along, and push.
- Produced: the status lines of SPEC-019 to SPEC-023 (Traceability was
  filled when each was built); the frozen item in
  `notes/wporg-submission.md` updated.
- Measured: CI of `81187f2` and `975d295` green; the verifier, demo and
  Content Credentials repositories no longer name the old plugin.
- Decided by Maurice: SPEC-019 to SPEC-023 implemented; push.

## 2026-09-28 — 0.1.0 released in the plugin directory

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: after the approval, install Subversion, prepare the SVN working
  copy, and check the public page once Maurice had committed.
- Produced: the working copy (outside the repository): `trunk/` from the
  approved zip, `tags/0.1.0/` by `svn cp`, the eight images in `assets/`;
  section 3 and 4 of `notes/wporg-submission.md` updated.
- Measured: the approved zip (downloaded from the review's link) equals
  the zip kept in `build/submitted/`; no shipped file changed between
  `432a64b` and `c3c972d`; after r3716634 the public download unpacks to
  the same files as the approved zip, and the plugin API reports 0.1.0
  with four screenshots, two banners and two icons.
- Reasoned: search results can take up to 72 hours (the approval email).
- Decided by Maurice: the SVN commit (done by him). Not pushed.

## 2026-09-28 — Tag v0.1.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: push, and tag v0.1.0.
- Produced: the annotated tag `v0.1.0` on `432a64b`, the commit whose
  build is the released zip (the zip names it in
  `vendor/composer/installed.php`); the checklist item ticked.
- Measured: `c6cdbfc` and the tag on `origin`.
- Decided by Maurice: push and tag.

## 2026-09-28 — GitHub release 0.1.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: a GitHub release for v0.1.0.
- Produced: the release, its notes from the `readme.txt` changelog, and
  the approved zip attached; the checklist item updated.
- Measured: the attached zip is 290,831 bytes, the same file as in
  `build/submitted/`.
- Decided by Maurice: make the release. Not pushed.

## 2026-09-28 — SPEC-024 drafted: a Live Preview

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: how to bring the plugin to people's attention; then look into
  the directory's Live Preview and write the spec.
- Produced: `specs/SPEC-024-live-preview.md` (draft).
- Measured: the handbook page "Previews and Blueprints"; a draft
  blueprint in Playground CLI installing 0.1.0 from the directory (PHP
  8.3.33, WordPress 7.1.2, openssl and mbstring present; five images
  checked after the due cron events, results as the integration tests
  expect; 12.6 s); CORS headers of the fixture URLs.
- Reasoned: the browser Playground behind the button, its load time, and
  WP-Cron for a visitor's own upload; to be measured with "Test Preview".
- Decided by Maurice: look into it and draft the spec. Not approved yet.

## 2026-09-28 — SPEC-024 built: the Live Preview's blueprint

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: approve SPEC-024; write the tests, then the blueprint.
- Produced: `.wordpress-org/blueprints/blueprint.json`;
  `tests/Unit/BlueprintTest.php`, `tests/Release/PreviewTest.php`, two
  helpers in `tests/Pest.php`; `@wp-playground/cli` 3.1.55 pinned; CI:
  full history in the check job (the test reads tag v0.1.0), and the one
  install script Playground CLI needs in the release job; section 4a in
  `notes/wporg-submission.md`; the spec's Traceability.
- Measured: the five tests red first (no blueprint), then green;
  `composer check` (67 tests) and the whole Release suite (15 tests) green
  locally; the committed blueprint, installing 0.1.0 from the directory,
  runs to the end in Playground CLI. With `npm ci --ignore-scripts` alone
  Playground CLI fails ("Failed to load fs-ext native module"); after
  `npm rebuild fs-ext-extra-prebuilt` it runs.
- Reasoned: the browser Playground behind the button; measured with "Test
  Preview" after the SVN commit.
- Decided by Maurice: SPEC-024 approved; build it. Not pushed.

## 2026-09-28 — The Live Preview measured in the browser

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: check the Test Preview once the blueprint was committed (r3716729).
- Measured: the directory imported the blueprint (served content equals
  git); no Test Preview button on the page while the account asks for
  two-factor authentication; the preview link opened in Chrome shows the
  five verdicts after about 12 s; an image uploaded in the preview stays
  "Check pending" (WP-Cron does not run there, `wp-cron.php` answers 503).
- Reasoned: that the missing two-factor authentication hides the button,
  from the directory's `Template::is_preview_available()`.
- Produced: section 4a of `notes/wporg-submission.md` updated.
- Decided by Maurice: nothing yet; how to handle uploads in the preview
  is open (SPEC-024, open question 1). Not pushed.

## 2026-09-28 — SPEC-024 amendment 1 proposed: checks in the preview

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: write the amendment for checking a visitor's own upload in the
  preview.
- Produced: amendment 1 in `specs/SPEC-024-live-preview.md` (proposed):
  a must-use plugin written by the blueprint that runs the plugin's
  `tracefern_check` queue on admin page loads when it is due; AC6, AC7,
  and an addition to AC1.
- Measured: see the previous entry (WP-Cron does not run in the browser
  Playground; the browser uploader redirects to the Media Library).
- Reasoned: that the drag-and-drop uploader's image is checked on the
  next admin page; that `admin_init` runs before the upload creates the
  attachment.
- Decided by Maurice: write the amendment. Not approved yet; not pushed.

## 2026-09-28 — SPEC-024 amendment 1 built: checks in the preview

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: approve amendment 1; tests, then the must-use plugin; correct
  AC6's wording (approved by Maurice).
- Produced: the blueprint writes `mu-plugins/tracefern-preview-checks.php`
  (on `admin_init`, runs `tracefern_check` when it is due); tests for AC1
  (amendment), AC6 and AC7 with a harness that loads `wp-admin/upload.php`
  through `admin.php` as the logged-in admin and logs each admin load;
  AC6's wording corrected; Traceability; checklist in
  `notes/wporg-submission.md`.
- Measured: Playground CLI 3.1.55 skips the `request` step ("no longer
  supported"); inside `runPHP`, Playground's auto-login redirects on
  `init` unless its cookie is set, and the user must be resolved again
  after setting the auth cookies. AC1 (amendment) and AC6 red first for
  the right reason, AC7 green before and after (it guards against harm);
  all green after; `composer check` (68 tests) and the Release suite (17
  tests) green; the committed blueprint runs on its own.
- Reasoned: that the browser Playground behaves like the CLI here; to be
  measured after the SVN commit.
- Decided by Maurice: amendment 1 approved; AC6 wording corrected. Not
  pushed.

## 2026-09-28 — SPEC-025 drafted: say what sets the plugin apart

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: make it clear on the plugin page that this plugin differs from
  plugins that label AI images without verifying; write the spec.
- Produced: `specs/SPEC-025-say-what-sets-it-apart.md` (draft): a new
  short description, a first Description paragraph and a first FAQ
  question, no other plugin named.
- Measured: four AI-label plugins from the directory in Playground with
  the SPEC-024 fixtures (the changed AI image labelled as the intact one
  by three; the camera photo labelled AI by two); a code search of
  thirteen that read C2PA (no signature or hash check found); the
  handbook pages on the stable tag and on Subversion.
- Reasoned: that a readme-only edit of the stable tag needs no new
  version.
- Decided by Maurice: write the spec; do not write the measurements into
  `notes/`. Not approved yet; not pushed.

## 2026-09-28 — The preview checks a visitor's upload (measured)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: check the preview in the browser after the SVN commit r3716856.
- Measured: the directory served the new blueprint from 12:43 (32
  minutes after the commit), same content as git; in Chrome, the five
  verdicts after about 25 s; an image uploaded through the browser
  uploader got "Intact: signer not trusted" (`Valid`) on the redirect to
  the Media Library.
- Reasoned: the drag-and-drop uploader (checked on the next admin page);
  not measured.
- Produced: the checklist item in `notes/wporg-submission.md`.
- Decided by Maurice: the SVN commit (done by him). Not pushed.

## 2026-09-28 — SPEC-025 built: the readme says what sets the plugin apart

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: approve SPEC-025 with option (a) and without plugin names; the
  tests, then the text.
- Produced: the short description, the first Description paragraph and
  the first FAQ question in `readme.txt`; four tests in
  `tests/Unit/ReadmeTest.php`; the spec anonymised and its Traceability.
  The two unpushed commits that named the measured plugins were rewritten
  before any push, so the names are not in the published history.
- Measured: AC1–AC3 red first (text absent), AC4 green before and after
  (a guard) and red with a planted link to another plugin; all green
  after two fixes in the test code (an answer regex that stopped at the
  first line end; an allow-list that tripped the old-name test); `composer
  check` (72 tests) and the Release suite with Plugin Check (17 tests)
  green; `readme.txt` 8,900 bytes.
- Decided by Maurice: SPEC-025 approved, (a) a readme-only update of
  trunk and tags/0.1.0, names anonymised. Not pushed.

## 2026-09-28 — SPEC-026 drafted: other plugins can read the verdict

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: how much work a connection to WordPress's C2PA Monitor would be;
  then a spec for the first option, a readable verdict for any plugin.
- Produced: `specs/SPEC-026-verdict-for-other-plugins.md` (draft): a
  `tracefern_verdict` filter returning a documented array built by the
  column's own code; a FAQ entry.
- Measured: the Monitor's code in WordPress/ai#459 (no filters or actions
  of its own; column `wpai_c2pa`; meta `_wpai_monitor_record`).
- Reasoned: that a filter with a `null` default needs no dependency; that
  the Monitor or label plugins could use it.
- Decided by Maurice: write the spec. Not approved yet; not pushed.

## 2026-09-28 — SPEC-026 built: other plugins can read the verdict (0.1.1)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: approve SPEC-026 (version 0.2.0, changed the same day to
  0.1.1); tests, then the code.
- Produced: `src/Verdict.php` (the `tracefern_verdict` filter);
  `Display::verdict()` built from the column's own reading of the entry,
  and `Display::visible()` split from `Display::text()`; three
  `MediaScreens` helpers made public; the FAQ entry; version 0.1.1 in the
  header, `Stable tag` and changelog; `tests/Integration/VerdictTest.php`
  and a readme test; the spec's Traceability.
- Measured: the eight tests red first (no filter, no FAQ), then green
  after one fix in the test code (a message passed to `toContain()`,
  which takes several needles, became a second needle); `composer check`
  (74 tests), the integration suite (159), the Release suite with Plugin
  Check (17) and the multisite suite (7) green locally.
- Decided by Maurice: SPEC-026 approved; 0.1.1. Not pushed; not released.

## 2026-09-28 — 0.1.1 released

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: prepare the 0.1.1 release; after Maurice's SVN commit, check it,
  tag `v0.1.1` and make a GitHub release.
- Produced: the build from `46e9f47` in `trunk/` and `tags/0.1.1` of the
  SVN working copy; the tag `v0.1.1`; the GitHub release with that zip;
  the release recorded in `notes/wporg-submission.md` (also the
  readme-only update of SPEC-025).
- Measured: the Release suite green on the committed build (an earlier
  local run preceded the commit and so built the previous one); the
  plugin API reported 0.1.1 at 14:53, 39 minutes after r3717131; the
  public download unpacks to the same files as the build.
- Decided by Maurice: the SVN commit (done by him), the tag and the
  GitHub release. Not pushed.

## 2026-09-28 — The bundled verifier to v0.2.6

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the verifier's "ja, breng de plugin en de demo naar 0.2.6"; after
  the review, "baseline naar 4 akkoord".
- Produced: `composer.json` requires `^0.2.6`, `composer.lock` at v0.2.6
  (`32ab4eb`); `tests/wpcs-verifier-baseline.json`
  (`obfuscation_base64_decode` 4, verifier v0.2.6); SPEC-006 amendment
  8; `NOTES.md` (the upgrade step done for v0.2.6).
- Measured: `composer check` (74 passed); `composer test:multisite` (7
  passed); `composer test:integration` (159 passed);
  `composer test:release` first 16 passed and AC4 failed
  (`obfuscation_base64_decode: 4 (baseline 3)`), then 17 passed. The
  sniff over the bundled verifier's `src/` without `Cli/`: 642 findings,
  every count equal to the new baseline; the new one is
  `Trust/Certificate.php:305`, `rsaExponent()`.
- Decided by Maurice: baseline 4 reviewed and accepted.

## 2026-09-28 — 0.1.2 prepared

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "bereid 0.1.2 voor".
- Produced: version 0.1.2 in the plugin header and `Stable tag`; the
  changelog entry; the build from this commit in `trunk/` and
  `tags/0.1.2` of the SVN working copy (not committed).
- Measured: `composer check` (74 passed); the Release suite on the
  committed build (see the next entry).
- Decided by Maurice: prepare 0.1.2. The SVN commit, tag and GitHub
  release wait for him.

## 2026-09-28 — 0.1.2 released

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "svn commit gedaan, controleer de release"; then "probeer
  opnieuw" after the session's tool check failed four times.
- Produced: the release recorded in `notes/wporg-submission.md`.
- Measured: `svn log` (r3717314 by Maurice, 15:58); `svn ls tags/` (0.1.0,
  0.1.1, 0.1.2); `Stable tag: 0.1.2` in `trunk/` and `tags/0.1.2/`; the
  plugin API reports 0.1.2; the public download unpacks to the same files
  as the build (`diff -r` empty) and names verifier v0.2.6; the plugin
  page returns 200.
- Found done by Maurice: `main` pushed to `ebbcb62`, the annotated tag
  `v0.1.2` on `ebbcb62` and the GitHub release 0.1.2 with its zip. The
  release asset differs in bytes from `build/submitted/`'s copy
  (rebuilt at 16:07, 15:55 for the copy) but unpacks to the same files
  (`diff -r` empty).
- Decided by Maurice: the SVN commit, the push, the tag and the GitHub
  release (all done by him).

## 2026-09-28 — The 0.1.2 record corrected

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: correct the 0.1.2 entry in `notes/wporg-submission.md` and push.
- Produced: the entry now says the tag and the GitHub release were made
  on Maurice's go, after the entry was written, and that the release's
  zip holds exactly the files of SVN `tags/0.1.2` (SHA-256 `5ad5a395…`).
- Measured: the public 0.1.2 download unpacks to the same files as SVN
  `tags/0.1.2` (16:08); a rebuild of `ebbcb62` differs from it only in
  Composer's autoloader class name, which changes with every build.
- Decided by Maurice: the correction and the push.

## 2026-09-28 — SPEC-027 drafted: AI in the image's history

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: test the sample files C2PA staff shared, then draft a spec for
  what they showed.
- Produced: `specs/SPEC-027-ai-in-the-history.md` (draft). `ai` also
  follows `parentOf` ingredients; a new `ai_edited` key and label for
  `compositeWithTrainedAlgorithmicMedia` and for AI in `componentOf` or
  `inputTo` ingredients; an ingredient is followed only when its failures
  are at most `signingCredential.untrusted`.
- Measured: with verifier v0.2.6 and the bundled trust settings, both
  shared samples are `Trusted` with no ingredient failures, and neither
  gets a label today. One has AI origin two `parentOf` steps down; the
  other has `compositeWithTrainedAlgorithmicMedia` in the active
  manifest. `c2pa-rs-ocsp.jpg` is `Valid`, with a `componentOf` AI
  ingredient whose only failure is `signingCredential.untrusted`. A scan
  of all JPEG, PNG and WebP fixtures here and in the verifier found no
  other licensed file with AI in an ingredient. The samples are not in
  the repository: their licence is unknown.
- Reasoned: the meaning given to the three relationships, and the
  ingredient bar (see the spec's References).
- Decided by Maurice: that the spec is written. Its open questions are
  his.

## 2026-09-28 — SPEC-027 implemented: AI in the image's history

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build SPEC-027 as approved (proposals 2–4; a fixture of our
  own), then amendments 1 and 2.
- Produced: `Outcome::aiHistory()` (two walks: the parent line, then the
  whole history), the stored key `ai_edited`, the label "AI-edited
  (signed)" in the column and the details, `ai_edited` in the
  `tracefern_verdict` filter, the readme text; tests in
  `tests/Unit/AiHistoryTest.php` and `tests/Integration/AiHistoryTest.php`
  with an independent oracle in `tests/Pest.php`; the fixture
  `c2pa-verifier-ai-parent-chain.png`, copied from the verifier's step 178
  (`0cf13e4`, local).
- Measured: tests first, seen red. Unit: 19 failed (no `aiHistory()`),
  then the two amendment 2 cases failed. Integration: 13 failed (no
  `ai_edited`, no label, no fixture). Now: `composer check` green (95 unit
  tests, PHPStan max, Pint), integration 172 passed. With the bundled
  settings, `c2pa-rs-ocsp.jpg` gets "AI-edited (signed)", and its
  tampered copy is `Invalid` with no label. The new fixture is `Valid`
  and gets "AI-generated (signed)". While making it: an ingredient's
  recorded `validation_results` differ from the verifier's own
  `ingredientDeltas` (amendment 2).
- Reasoned: the relationship meanings and the ingredient bar (the spec's
  References).
- Decided by Maurice: approval with the proposals and his own fixture;
  amendments 1 and 2. Release as 0.1.3 still to come.

## 2026-09-28 — Prepare 0.1.3

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ga door", after the offer to prepare 0.1.3 for SPEC-027.
- Produced: `Version: 0.1.3` in the plugin header, `Stable tag: 0.1.3`,
  and a 0.1.3 changelog entry. The SPEC-027 readme text was shortened to
  keep `readme.txt` under the 10 KB its test enforces (10,549 → 10,140
  bytes).
- Measured: `composer check` green (95 unit tests); integration 172
  passed; `composer test:release` 17 passed; `composer test:multisite` 7
  passed. The zip is built from this commit, because `tools/build.sh`
  packs `HEAD`.
- Decided by Maurice: preparing the release. The SVN commit, push, tag
  and GitHub release are his, or wait for his go.

## 2026-09-28 — 0.1.3 released

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en zet SVN klaar"; then "akkoord, leg vast en
  maak tag v0.1.3 met release".
- Produced: `main` pushed to `0737d8f` (and the verifier to `0cf13e4`).
  The SVN working copy had `trunk/` replaced by the build and
  `tags/0.1.3` copied. The annotated tag `v0.1.3` on `0737d8f`; the
  GitHub release 0.1.3 with the zip; the record in
  `notes/wporg-submission.md`.
- Measured: CI green on `0737d8f`. SVN r3717745 by Maurice (20:26). The
  plugin API reported 0.1.3 by 20:36. The public download, the build and
  SVN `tags/0.1.3` hold the same files (`diff -r` empty).
- Decided by Maurice: the push, the SVN commit (done by him), the tag and
  the release.

## 2026-09-29 — Image optimizers measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "kan je kijken naar wat er nog met deze plugin zou moeten
  gebeuren?"; then, after the proposal to measure an image optimizer next
  to the plugin, "akkoord, begin met B".
- Produced: `notes/image-optimizer.md`; `NOTES.md` "Open" point 5, and
  the client-side processing item under "To measure" marked resolved (it
  was measured on 2026-09-26 in `notes/m1-original-file.md`, but never
  ticked off). No plugin code.
- Measured: EWWW Image Optimizer 8.8.0 at its defaults in wp-env
  (WordPress 7.1.2, PHP 8.3.35, aarch64; its x86-64 tools copied in by
  hand for the second round), six signed fixtures via WP-CLI. Its upload
  resize replaced the two large JPEGs before the check (stored `none`);
  its background PNG optimization after the check kept the manifest and
  broke its hash (shown "Changed since its check"; `wp tracefern check`
  then stored `Invalid`, `assertion.dataHash.mismatch`, shown "Does not
  verify"). The small JPEG and the WebP were left alone.
- Reasoned: the order of the two background queues is a race; other
  optimizers were not tested; a check or hash in `wp_handle_upload`
  before priority 10 would see the uploaded bytes.
- Decided by Maurice: to measure this. Which option, if any, becomes a
  spec is his.

## 2026-09-29 — Readme: image optimizers

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, doe a en stel b voor als spec" (a: say it in the
  readme; b: a spec for recording the upload's fingerprint).
- Produced: the FAQ answer "Why does a genuine photo say "Does not
  verify"?" names image optimizers, and says that one resizing the
  original on upload removes the Content Credentials; a readme test
  for it (group `image-optimizer`). No spec: Maurice asked for the text
  directly; it follows `notes/image-optimizer.md`.
- Measured: the new test failed first (no mention of optimizers), then
  passed; `composer check` green (96 tests). `readme.txt` is 10,205
  bytes, under the 10,240 its test allows.
- Decided by Maurice: this readme text.

## 2026-09-29 — Draft SPEC-028: changed after upload

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: the same request, part b.
- Produced: `specs/SPEC-028-changed-after-upload.md`, status `draft`: a
  SHA-256 fingerprint of the upload taken at the earliest priority of
  `wp_handle_upload`, stored at `add_attachment`, compared by the check;
  the display adds "Changed after upload" next to the verifier's verdict.
  Eight acceptance criteria, three open questions (wording, readme room,
  a size limit for hashing).
- Measured: nothing new; it rests on `notes/image-optimizer.md` and
  `notes/m1-original-file.md`. Read in core 7.1.2: `_wp_handle_upload()`
  applies `wp_handle_upload` for sideloads too (`file.php:1074`).
- Reasoned: that the earliest priority runs before optimizers resizing
  there; the hashing cost.
- Decided by Maurice: to propose this as a spec. Approval is his.

## 2026-09-29 — Changelog to the GitHub releases; SPEC-028 questions

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "tekst akkoord; verplaats oude changelog naar GitHub releases".
- Produced: `readme.txt` keeps the 0.1.3 changelog entry and links the
  earlier ones to the GitHub releases; a readme test for that (group
  `changelog`). SPEC-028's two blocking questions marked resolved.
- Measured: the GitHub releases 0.1.0, 0.1.1 and 0.1.2 exist and hold the
  removed changelog text (`gh release view`), so nothing was published.
  The new test failed first, then passed; `composer check` green (97
  tests). `readme.txt` is 9,571 bytes.
- Decided by Maurice: the SPEC-028 wording; the changelog move.

## 2026-09-29 — EXIF rotation measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, begin met meting A" (a signed photo with EXIF
  rotation, the `-rotated` case `notes/m1-original-file.md` left open).
- Produced: `notes/exif-rotation.md`; `NOTES.md` "Open" point 6, and the
  `-rotated` case under "To measure" marked measured. No plugin code.
- Measured: three signed fixtures with orientation 6 from the verifier's
  tree (`c2pa-rs/no_alg.jpg`, two Truepic photos) via WP-CLI, REST and
  the block editor in Chrome 153 with client-side processing. WP-CLI and
  REST: the plugin checks the upload and equals the CLI (state and
  failure codes). Block editor: it stores `none`, having checked the
  browser's `-rotated-1` / `-scaled-1` copy; for the large photo
  `original_image` itself names the `-rotated-1` copy. Controls without
  rotation on the block editor route were correct.
- Reasoned: the cause, `UploadHook::shownFile()` matching only exact
  `-scaled` / `-rotated` names, so `onMetadataUpdate()` moves the kept
  path to the copy.
- Decided by Maurice: to measure this. The fix needs a spec.

## 2026-09-29 — Draft SPEC-029: the browser's copies

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, stel SPEC-029 op".
- Produced: `specs/SPEC-029-browser-copies.md`, status `draft`: a
  metadata update made while serving the finalize route does not move
  the kept path; a kept `-rotated-<n>` / `-scaled-<n>` copy is resolved to
  its upload when that file exists, so `wp tracefern check` repairs
  images stored wrongly; two fixtures to add. Seven acceptance criteria.
  A line added to `notes/exif-rotation.md`.
- Measured: the `_wp_sideloaded_file` rows after finalize (none, none and
  two for the three block-editor uploads), so core's own record cannot
  identify a copy later; a first draft relied on it and was rewritten.
- Reasoned: the browser's request sequence and the `-1` suffix, read in
  core 7.1.2 (`sideload_item()`, `finalize_item()`,
  `filter_wp_unique_filename()`, `upload-media.js`).
- Decided by Maurice: to draft this spec. Approval is his.

## 2026-09-29 — SPEC-029 built (tests first), with two amendments

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, SPEC-029 approved, bouw hem"; then, after each finding
  while building, "akkoord, wijziging 1 approved, bouw hem", "akkoord,
  doe die meting" and "akkoord, wijziging 2 approved, bouw hem".
- Produced: `UploadHook` notes the block editor's `sideload` and
  `finalize` requests (`rest_request_before_callbacks`); a finalize
  metadata update no longer moves the kept path; copies attached in those
  requests are recorded in `_tracefern_browser_copies`, and
  `fileToCheck()` uses the kept upload for them (display and
  `wp tracefern check`); uninstall removes the new key. Tests:
  `tests/Integration/BrowserCopyTest.php` and a REST replay of the
  browser, `browserUpload()`, in `tests/Pest.php`. Fixtures
  `c2pa-rs-no_alg.jpg` and `truepic-20230212-camera.jpg` with their rows
  in `tests/Fixtures/README.md`. SPEC-029 status `implemented`, with
  Traceability; `notes/exif-rotation.md` extended; `NOTES.md` point 6
  closed.
- Measured: amendment 1 — the approved name rule picked another
  attachment's file for two uploads with the same name (test environment,
  attachments 34093/34096). Amendment 2 — in Chrome 153 the browser sent
  its sideloads twice and no `finalize` for the large rotated photo
  (temporary server probe, removed). Red first: AC1, AC2, AC5, AC6, AC8
  and then AC9 failed before the code, AC3 and AC4 passed (unchanged
  behaviour). Green: the 8 SPEC-029 tests; integration 180 passed;
  `composer check` green (97 unit tests). By hand in Chrome 153: both
  fixtures stored `Invalid` with the CLI's codes on the upload, column
  "Does not verify".
- Reasoned: that the REST replay matches the browser for the cases it
  replays (checked by hand for two uploads only).
- Decided by Maurice: the spec and both amendments. The fixture name in
  the spec was changed after approval (`no_alg.jpg` →
  `c2pa-rs-no_alg.jpg`) and reported to him.

## 2026-09-29 — SPEC-028 draft brought up to date

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "eerst 28" (SPEC-028 before pushing).
- Produced: SPEC-028's open question on a size limit answered with a
  measurement and a proposal (no limit); a paragraph on the block editor
  route now that SPEC-029 keeps the upload. Still `draft`.
- Measured: `hash_file('sha256', …)` in the wp-env container (PHP 8.3.35,
  aarch64), best of five: 26.7 ms for 5.6 MB, 242 ms for 50 MB.
- Decided by Maurice: approval of SPEC-028 is his.

## 2026-09-29 — No Composer time limit for the test scripts

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "kan de integratiesuite niet wat sneller, het duurt lang
  altijd"; then "akkoord, doe 1 en 2" (1: run only the affected groups
  while building, the full suite once before a commit; 2: this).
- Produced: `"process-timeout": 0` in `composer.json`'s `config`, so
  `composer test:integration` is no longer stopped after 300 seconds.
- Measured: before, `composer test:integration` was stopped by Composer's
  300-second limit locally while Pest alone passed in 295 s; after,
  through Composer, 187 passed in 317 s. A WP-CLI call in the test
  container costs 0.2–0.3 s; that is where the time goes.
- Reasoned: CI runs the same command, so it would have hit the limit as
  the suite grew. Parallel runs are unsafe (one shared database and
  check queue).
- Decided by Maurice: 1 and 2; a faster harness is left for later.

## 2026-09-29 — SPEC-028 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, SPEC-028 approved, bouw hem".
- Produced: `UploadHook::fingerprint()` on `wp_handle_upload` at
  `PHP_INT_MIN` (SHA-256 and size of a JPEG, PNG or WebP as it arrives),
  stored at `add_attachment` in `_tracefern_upload` with its path;
  `checkAndStore()` records `changed_after_upload` when the file at that
  path differs; `Display` shows "Changed after upload: this is not the
  file that was uploaded" next to the verdict, and one sentence in the
  details; a `--altered` badge style; the readme FAQ names the line;
  uninstall removes the key. Tests: `ChangedAfterUploadTest` (integration
  and unit), a readme test, and `recompressedPng()` in `tests/Pest.php`
  (the shared `keptPath()` and `sameAsHostFile()` moved there too).
  SPEC-028 status `implemented`; `NOTES.md` point 5 closed.
- Measured: `recompressedPng()` keeps the pixels and the manifest and
  gives the CLI's `assertion.dataHash.mismatch`. Red first: 8 of 9
  SPEC-028 tests failed before the code (AC5, which checks that nothing
  happens, passed). Green: the 9 tests; `composer check` (99 unit tests);
  the affected groups (SPEC-001, -002, -005, -008, -014, -018, -028,
  -029: 83 passed in 139 s); the full integration suite once before this
  commit (187 passed in 317 s).
- Decided by Maurice: the spec, its wording and no size limit.

## 2026-09-29 — Spec housekeeping

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, rond 1 en 2 af" (after the list of open findings).
- Produced: SPEC-024, SPEC-025 and SPEC-026 set to `implemented`; SPEC-029's
  open question on `--state=none` marked lapsed by its amendment 1.
- Measured: the three specs' Traceability tables are filled, and their
  work is committed (`b481283`/`6c72a54`, `7582abf`, `46e9f47`).
- Decided by Maurice: this housekeeping.

## 2026-09-29 — Prepare 0.1.4

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, bereid 0.1.4 voor".
- Produced: `Version: 0.1.4` in the plugin header, `Stable tag: 0.1.4`,
  and the 0.1.4 changelog entry (SPEC-029, with the advice to upload
  again rotated photos from the block editor; SPEC-028) in place of
  0.1.3's, which is in its GitHub release. `readme.txt` is 9,800 bytes.
- Measured: `composer check` green (99 unit tests). The suites on the
  build follow in the release record.
- Decided by Maurice: preparing the release. The SVN commit, push, tag
  and GitHub release are his, or wait for his go.

## 2026-09-29 — 0.1.4 released

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, zet SVN klaar na groene CI"; "gecommit, revisie";
  "akkoord, maak tag en release".
- Produced: after CI went green on `10d5f01`, a fresh SVN working copy
  with `trunk/` replaced by the build and `tags/0.1.4` copied; the
  annotated tag `v0.1.4` on `10d5f01`; the GitHub release 0.1.4 with the
  zip; the record in `notes/wporg-submission.md`.
- Measured: CI green on `10d5f01` (all nine jobs). SVN r3718293 by
  Maurice (07:35), found in the SVN log. An export of SVN `tags/0.1.4`,
  the public download and the build hold the same files (`diff -r`
  empty); the plugin API reported 0.1.4 by 07:36; the plugin page
  returns 200.
- Decided by Maurice: the SVN commit (done by him), the tag and the
  release.

## 2026-09-29 — Rotated large photo reproduced on a clean WordPress

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, begin met stap 1" (reproduce the core behaviour found
  during SPEC-029 without this plugin, before any report to WordPress).
- Produced: a section in `notes/exif-rotation.md`. No plugin code. The
  release environment was restored (probe removed, plugins reactivated).
- Measured: in WordPress 7.1.2 with no plugins active, Chrome 153, the
  Truepic photo (EXIF 6, 4032×3024) was processed twice and never
  finalized, 2 of 2 runs: no image sizes and no `original_image` in its
  metadata, `wp_get_original_image_path()` returning `-scaled-2`, 16
  unreferenced files. Controls finalized correctly: a large photo without
  rotation, and a small rotated one.
- Reasoned: none beyond the note's wording.
- Decided by Maurice: to reproduce this. Whether and where to report it
  is his.

## 2026-09-29 — Rotated large photo measured with Gutenberg 24.0.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: Maurice noticed that the issue form's "tested with all plugins
  deactivated except Gutenberg" did not hold; "akkoord, doe de meting
  met Gutenberg".
- Produced: a section in `notes/exif-rotation.md`; the issue draft for
  WordPress/gutenberg rewritten around `original_image` and filled into
  the form in Maurice's browser (not submitted; he submits). The release
  environment was restored (probe removed, Gutenberg deleted, plugins
  reactivated).
- Measured: with only Gutenberg 24.0.0 active, 2 of 2 runs: one round of
  sideloads and a finalize, but `original_image` names the rotated copy;
  controls correct. The double processing seen with WordPress 7.1.2's
  bundled packages did not occur.
- Decided by Maurice: the measurement; whether to submit the issue.

## 2026-09-29 — Gutenberg issue recorded

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ingediend, issue #83".
- Produced: the issue number in `notes/exif-rotation.md` and `NOTES.md`
  point 6.
- Measured: WordPress/gutenberg#83757, opened by Maurice at 05:54 UTC,
  found by author search.
- Decided by Maurice: submitting the issue (done by him).

## 2026-09-29 — Draft SPEC-030: a weekly maintenance check

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, stel SPEC-030 op".
- Produced: `specs/SPEC-030-weekly-maintenance-check.md`, status
  `draft`: a script in `tools/` compares `Tested up to`, the bundled
  trust-list commit and the locked verifier with the current WordPress
  release, trust-list commit and verifier tag; a weekly workflow opens
  one `maintenance` issue when something is behind. It changes nothing
  itself. Eight criteria, two open questions (timing, a public issue).
- Measured: the current values (WordPress 7.1.2, trust lists `99927ca`,
  verifier `v0.2.6`); `/tools` is `export-ignore`; the DigiCert root is
  valid until 2038-01-15; `NoNetworkTest` covers `src/` and the main
  file; `tools` is outside PHPStan's paths and excluded by Pint.
- Decided by Maurice: to draft this spec. Approval is his.

## 2026-09-29 — SPEC-030 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, SPEC-030 approved, bouw hem". The two open questions
  were not answered; the proposals (Monday 06:00 UTC, a public issue)
  are recorded as approved with the spec.
- Produced: `tools/maintenance-check.php` (readers for the three local
  and three current values, the comparison, a JSON report or nothing);
  `.github/workflows/maintenance.yml` (weekly and by hand, `contents:
  read`, `issues: write`, one `maintenance` issue per distinct title);
  `tests/Unit/MaintenanceCheckTest.php`; the script added to PHPStan's
  paths and no longer excluded by Pint. SPEC-030 Traceability filled;
  status stays `approved` until AC8.
- Measured: red first (the script did not exist); green: 16 SPEC-030
  tests, `composer check` (115 unit tests). The script against the real
  sources: nothing to report, exit 0; with older local values: all three
  reported. The workflow YAML parses; the duplicate filter works on sample
  data. PHP 8.5 flagged `$http_response_header` at compile time, so the
  status comes from `stream_get_meta_data()`. The integration suite was
  not run: no plugin code changed.
- Decided by Maurice: the spec. AC8 needs a push and one manual run.

## 2026-09-29 — SPEC-030 checked on GitHub

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push de twee commits en start de workflow".
- Produced: SPEC-030 status `implemented`, AC8 filled.
- Measured: `0413140` and `e23fcc7` pushed; the `maintenance` workflow
  started by hand (run 36529574384 on `e23fcc7`): green, "All current.",
  no issue and no label created. The branch that opens an issue, and its
  duplicate search, did not run, because nothing is behind today.
- Decided by Maurice: the push and the manual run.

## 2026-09-29 — SPEC-025: proposed amendment 1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, stel wijziging 1 op SPEC-025 op" (after comparing the
  plugins a directory search for "c2pa" returns).
- Produced: a proposed amendment in `specs/SPEC-025-say-what-sets-it-apart.md`:
  a second paragraph for the first FAQ answer on what sets the
  verification apart (server, every upload, trust lists, "Verified"),
  and a new AC6. No other plugin named.
- Measured: the plugin API's 28 results for "c2pa" and the descriptions
  of the twelve that mention C2PA; one, added that day, verifies in the
  browser without a trust list (by its own description; not installed).
- Decided by Maurice: to draft the amendment. Approval is his.

## 2026-09-29 — SPEC-025 amendment 1 built

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, wijziging 1 approved, voer hem door".
- Produced: the second paragraph of the first FAQ answer in `readme.txt`;
  a readme test for AC6; the amendment marked approved and its
  Traceability row.
- Measured: the new test failed first (one paragraph, not two), then
  passed; `composer check` green (116 unit tests). `readme.txt` is 10,017
  bytes.
- Decided by Maurice: the amendment. The SVN readme update is his to
  commit.

## 2026-09-29 — Draft SPEC-031: check existing images from the settings page

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "maar maak ook iets voor die knop" (a way to check existing
  images without WP-CLI).
- Produced: `specs/SPEC-031-check-existing-images.md`, status `draft`: a
  section on Settings → Tracefern with "Check images that were never
  checked" and "Check all images again", run in the existing queue from
  one option (no per-image writes up front), uploads first, each image
  claimed before its check so one that dies does not stop the run,
  progress and a Stop button. Nine criteria, two open questions.
- Measured: nothing new; read `SettingsPage`, `RecheckCommand::select()`
  and the queue in `UploadHook`, and the SPEC-015 test hook.
- Decided by Maurice: to draft this spec. Approval is his.

## 2026-09-29 — SPEC-031 built (tests first), with amendment 1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push de commits, SPEC-031 approved, bouw hem"; "akkoord,
  wijziging 1 approved, maak het af"; "pas de readme-FAQ ook aan". The
  two open questions were not answered; the proposals (both buttons, no
  confirmation) are recorded as approved.
- Produced: `src/ExistingImages.php` (a run in one option, images claimed
  one at a time by ascending ID); `UploadHook::runQueue()` takes a run's
  images after pending uploads (`runExisting()`, the file choice of
  `wp tracefern check`); the "Existing images" section, its two buttons,
  progress, Stop and the admin-post handlers in `SettingsPage`; the
  settings sentence; uninstall removes the option. Readme: the feature
  list, installation step 4 and two FAQ answers point at the buttons
  before WP-CLI. Tests: `tests/Integration/ExistingImagesTest.php`,
  `tests/Unit/ExistingImagesTest.php`, a readme test,
  `emptyTestEnvironment()` extended. SPEC-031 `implemented`, Traceability
  filled. Amendment 1 renamed "backfill" to "existing images", because
  SPEC-015 AC11 keeps that word out of `src/`.
- Measured: red first (9 of 10 SPEC-031 tests failed; the tenth checks
  that nothing happens without permission); green: 10 SPEC-031 tests,
  `composer check` (119 unit tests), integration 196, multisite 7. In the
  dev site Maurice's "Check all images again" checked 34 images within a
  second; the page does not refresh itself, so progress shows only after
  a reload.
- Reasoned: on a quiet live site the runs wait for visits (WP-Cron), 20
  images per run.
- Decided by Maurice: the spec, amendment 1 and the readme change.

## 2026-09-29 — SPEC-031: Plugin Check findings fixed

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: part of "maak het af" (the release suite on the build).
- Produced: in `SettingsPage`, the capability and `check_admin_referer()`
  inline in each handler before `$_POST` is read, and the section's forms
  printed part by part with `wp_nonce_field()` echoing itself; the
  Traceability row for AC6 follows.
- Measured: the Release suite on `f272e48` failed Plugin Check AC3 (three
  `NonceVerification.Missing` warnings, two `EscapeOutput` errors on the
  form HTML built in a closure); `composer check` had not seen them.
  After the fix: `composer check` (119), SPEC-031 tests (11) green; the
  Release suite follows on this commit.
- Decided by Maurice: nothing new; the fix keeps SPEC-031's behaviour.

## 2026-09-29 — SPEC-031: measured the wait, proposed amendment 2

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, meet het en stel de wijziging voor" (the check button
  seemed slow on the dev site).
- Produced: a proposed amendment 2 in SPEC-031: the section polls its
  progress every 3 seconds while a run is going, in an `aria-live`
  region, and reloads once when it has finished.
- Measured: with a temporary probe on the dev site (removed): the queue
  ran 18 ms after the press, in a WP-Cron request the button's request
  spawned; 34 images were done within about a second; the page after the
  redirect showed "0 of 34 done" and did not change. The web server's
  logs show three presses within 40 seconds at 07:03. The earlier
  "WP-Cron cannot start" came from `wp cron test` in the CLI container,
  which cannot reach the site.
- Decided by Maurice: to measure and propose. Approval is his.

## 2026-09-29 — SPEC-031 amendment 2 built (tests first)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, wijziging 2 approved, bouw hem"; "akkoord, commit en
  push als alles groen is".
- Produced: `SettingsPage::existingRunProgress()` (admin-ajax
  `tracefern_existing_progress`, capability and nonce, answering `done`,
  `total`, `finished` and the progress line), `progressLine()`, the
  progress line as an `aria-live` region, and a small script printed with
  `wp_print_inline_script_tag()` only while a run is going: it polls every
  3 seconds and reloads once when the run has finished. Two AC10 tests;
  Traceability row.
- Measured: red first (both AC10 tests failed); green: 13 SPEC-031 tests,
  `composer check` (119 unit tests), integration 198, multisite 7; the
  Release suite follows on this commit.
- Decided by Maurice: amendment 2, and committing and pushing when green.

## 2026-09-29 — Prepare 0.1.5

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, zet 0.1.5 klaar".
- Produced: `Version: 0.1.5`, `Stable tag: 0.1.5`, and the 0.1.5
  changelog entry (SPEC-031) in place of 0.1.4's, which is in its GitHub
  release. `readme.txt` is 9,997 bytes. The readme-only SVN update
  prepared earlier for SPEC-025 amendment 1 is dropped: 0.1.5 carries it.
- Measured: `composer check` green (119 unit tests). The suites on the
  build follow in the release record.
- Decided by Maurice: preparing the release. The SVN commit, push, tag
  and GitHub release are his, or wait for his go.

## 2026-09-29 — 0.1.5 released

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push als de suites groen zijn"; "ik heb gecommit";
  "akkoord, maak tag en release en push".
- Produced: `63be425` pushed; after CI went green, a fresh SVN working copy
  with `trunk/` replaced by the build and `tags/0.1.5` copied; the
  annotated tag `v0.1.5` on `63be425`; the GitHub release 0.1.5 with the
  zip; the record in `notes/wporg-submission.md`.
- Measured: CI green on `63be425` (all nine jobs). SVN r3718478 by
  Maurice (09:42), found in the SVN log. An export of SVN `tags/0.1.5`,
  the public download and the build hold the same files (`diff -r`
  empty); the plugin API reported 0.1.5 at once; the plugin page returns
  200.
- Decided by Maurice: the push, the SVN commit (done by him), the tag and
  the release.

## 2026-09-29 — Test gutenberg#83785 against the #83757 reproduction

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, test de PR lokaal met mijn reproductie"; "ja, leg vast".
- Produced: a run in the clean release environment with only Gutenberg
  active, first 24.0.0 and then the PR's CI plugin zip (`f7f6f4e`), with
  a temporary must-use probe; the section "The proposed fix,
  gutenberg#83785" in `notes/exif-rotation.md`; a draft comment for the
  PR, which is not posted. Probe, both Gutenberg copies, the test
  attachments and their files were removed afterwards.
- Measured: with the PR build the rotated Truepic photo gets one round
  of sideloads and a finalize, and `original_image` names the upload,
  byte-identical to the source (2 of 2); the two controls are unchanged.
  With 24.0.0 it was processed twice without finalize (2 of 2).
- Reasoned: that the variant seen with 24.0.0 differs between sessions;
  not investigated.
- Decided by Maurice: running the test and recording it. Posting the
  comment waits for his go.

## 2026-09-30 — Measure the plugin next to WP Offload Media

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "meet het met WP Offload Media"; "akkoord ook met image als het
  past"; "ja, gebruik versity".
- Produced: a run in the release environment with WP Offload Media Lite
  3.4.3 against a local S3-compatible gateway (Versity, in Docker,
  throwaway keys), configured by a temporary must-use plugin; three
  rounds (remove local off; on without delivery; on with delivery) on the
  WP-CLI and block editor routes; `notes/offload-media.md`; NOTES "Open" 3
  updated. Gateway, image, plugin, its tables and options, the probe and
  the test attachments were removed afterwards.
- Measured: with local media removed the plugin stores `error`
  (`unreadable`, or `exception` through the offload plugin's stream
  wrapper, which the verifier refuses as not seekable); the offloaded
  originals are byte-identical to the fixtures; a `php://temp` copy gives
  the CLI's `Valid`; opening the wrapper as seekable gives a wrong
  `Invalid` because the verifier treats a short read as the end of the
  file. One block editor upload was `Valid` because the check ran before
  the local file was removed.
- Reasoned: the REST route behaves as WP-CLI (not measured).
- Decided by Maurice: the measurement, the MinIO and then Versity image.
  What to do about it (a spec, a readme line, a verifier issue) is his.

## 2026-09-30 — Bundle c2pa-verifier 0.2.7

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, neem 0.2.7 op in de plugin"; "akkoord, keur
  amendement 9 goed en commit".
- Produced: `composer.json` `^0.2.7` and `composer.lock` (v0.2.6 →
  v0.2.7); `MaintenanceCheckTest` AC1 expects `v0.2.7`; the WPCS baseline
  for v0.2.7; SPEC-006 amendment 9; NOTES (verifier updates, "Open" 3).
- Measured: `composer check` failed once on `MaintenanceCheckTest` AC1,
  which pins the locked verifier (`v0.2.6` expected, `v0.2.7` found), then
  119 passed; integration 198, multisite 7, release 17 passed. `phpcs`
  on the shipped verifier: `file_system_operations_fread` 6 → 2 (in
  `Container/Read.php` and `Hash/BmffHashCheck.php`'s loop), every other
  count unchanged.
- Decided by Maurice: bundling 0.2.7 and approving SPEC-006 amendment 9.

## 2026-09-30 — Prepare 0.1.6

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, zet 0.1.6 klaar".
- Produced: `Version: 0.1.6`, `Stable tag: 0.1.6`, and the 0.1.6
  changelog entry (verifier 0.2.7) in place of 0.1.5's, which is in its
  GitHub release. `readme.txt` is under the 10,240-byte cap.
- Reasoned: the plugin itself never met the verifier's short-read fault
  (it opens only local files; an offload plugin's stream is refused
  earlier as not seekable), so the entry does not claim a visible fix.
- Decided by Maurice: preparing the release. The SVN commit, push, tag
  and GitHub release are his, or wait for his go.

## 2026-09-30 — 0.1.6 released

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en wacht op CI"; "ik heb gecommit"; "akkoord,
  maak tag en release en push".
- Produced: `605b3da` pushed with `4461cf9` and `c5d5f71`; after CI went
  green, the SVN working copy with `trunk/` replaced by the build and
  `tags/0.1.6` copied; the annotated tag `v0.1.6` on `605b3da`; the
  GitHub release 0.1.6 with the zip; the record in
  `notes/wporg-submission.md`.
- Measured: CI run 36676062646 green on `605b3da` (9 jobs). SVN r3720433
  by Maurice (08:14). An export of SVN `tags/0.1.6`, the public download
  and the build hold the same files (`diff -r` empty); the plugin API
  reported 0.1.6 at once; the plugin page returns 200.
- Decided by Maurice: the push, the SVN commit (done by him), the tag and
  the release.

## 2026-09-30 — Draft SPEC-032: check an offloaded original

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, schrijf de spec voor WP Offload Media".
- Produced: `specs/SPEC-032-offloaded-original.md` (draft); NOTES "Open" 3
  points at it.
- Measured: nothing new; the spec rests on `notes/offload-media.md`.
- Reasoned: that only stream wrappers a plugin registered may be copied
  (a stored path is untrusted), that display calls through a wrapper may
  each reach the storage (out of scope, to measure), and the proposals for
  the two blocking questions.
- Decided by Maurice: none yet; the size limit and the readme wording are
  his.

## 2026-09-30 — Approve SPEC-032

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, 64 MiB en jouw readme-tekst".
- Produced: SPEC-032 `approved`, with both open questions resolved in its
  text and AC8 made testable.
- Decided by Maurice: a fixed 64 MiB limit; the readme sentence as
  proposed.

## 2026-09-30 — Build SPEC-032: check an offloaded original

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, schrijf de tests"; "akkoord, bouw de oplossing".
- Produced: `tests/Integration/fake-offload.php` (a stand-in offload plugin
  whose stream does not seek, as the AWS wrapper), `OffloadTest.php`
  (AC1–AC6), the AC8 readme test; `Checker` copies a path in a
  plugin-registered (`user-space`) stream wrapper into `php://temp`, at
  most 64 MiB, refuses PHP's own wrappers by name, and refuses a copy
  that fails or ends before its stated size; the reason `too_large`;
  "Changed after upload" compares the copy's hash when the upload's path
  ends the stream path; the readme line and FAQ; SPEC-026 amendment 1
  proposed (the new reason).
- Measured: before the change the SPEC-032 group gave 7 failed, 4 passed
  (AC1 and AC2 stored `error`/`exception`, as with WP Offload Media; AC3
  `php`, `data`, `phar` and AC5 `fail_open` passed before: PHP cannot stat
  those paths or the open fails, so they guard the rule). After: 11
  passed. `composer check` 120, integration 208, multisite 7. Three faults
  in the first test set-up, fixed before the run above: a seekable fake
  wrapper (AC1/AC2 passed on the old code), one that allowed rewind() at
  0 (the verifier then said `Invalid`), and a trap on `phar://` that broke
  WP-CLI itself.
- Reasoned: that a stated size larger than the limit could be refused
  before any download (not done; the spec bounds the copy).
- Decided by Maurice: building it.

## 2026-09-30 — SPEC-032 AC7 measured; implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, bouw de oplossing" (AC7 is part of the approved spec).
- Produced: `notes/offload-media.md` "After SPEC-032"; SPEC-032
  `implemented` with its Traceability; NOTES "Open" 3.
- Measured: the Release suite on `904a206`: 12 passed, 5 failed, all five
  in `PreviewTest`, which could not download
  `https://playground.wordpress.net/wp-cli.phar` (HTTP 403 with a
  short-lived `_hcc` cookie for every user agent: the CDN's bot check; not
  bypassed). Plugin Check and the WPCS baseline passed. AC7 with WP Offload
  Media Lite 3.4.3 and a local Versity gateway (pulled again, removed
  afterwards): both test files `Valid`, local originals gone, the
  originals read through `s3useast1://`; CLI exit 0 on both.
- Decided by Maurice: none in this entry.

## 2026-09-30 — Confirm SPEC-026 amendment 1; push SPEC-032

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, bevestig amendement 1 en push de commits".
- Produced: SPEC-026 amendment 1 confirmed; `main` pushed with SPEC-032
  (draft, approval, build, measurement) and this entry.
- Decided by Maurice: confirming amendment 1 (the reason `too_large`) and
  the push.

## 2026-09-30 — Bundle c2pa-verifier 0.2.8

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "stop het ook in de wp plugin"; then "akkoord, amendement 10
  goedgekeurd".
- Produced: `composer.json` `^0.2.8`, `composer.lock` on v0.2.8;
  `MaintenanceCheckTest` expects v0.2.8; the WPCS baseline for v0.2.8;
  SPEC-006 amendment 10; NOTES "Open" 4.
- Measured: `composer check` exit 0, 120 passed; `composer test:release`
  before the baseline update: 1 failed, AC4
  `ExceptionNotEscaped: 634 (baseline 621)`; `phpcs` per file on v0.2.7's
  and v0.2.8's `src/`: all 13 in `Hash/BmffHashCheck.php` (21 → 34);
  after the update `composer test:release` exit 0, 17 passed.
- Decided by Maurice: amendment 10 approved after his review.

## 2026-09-30 — Prepare 0.1.7: bundle c2pa-verifier 0.2.8

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "stop het ook in de wp plugin".
- Produced: the plugin header and `readme.txt` at 0.1.7, with its
  changelog entry.
- Measured: `composer test:release` exit 0, 17 passed. `composer check`
  first failed: `ReadmeTest` found `readme.txt` at 10,297 bytes, over
  wordpress.org's 10,240 (the first changelog line was too long). The
  line was shortened; `readme.txt` 10,147 bytes, `composer check` exit 0.
- Decided by Maurice: none in this entry; push, tag and the WordPress.org
  commit wait for his go.

## 2026-09-30 — 0.1.7 released

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en breng plugin 0.1.7 uit"; "ik heb gecommit";
  "akkoord, zet de tag als CI groen is".
- Produced: `eaf8530` and `a028c48` pushed; the SVN working copy with
  `trunk/` replaced by the build and `tags/0.1.7` copied; the annotated tag
  `v0.1.7` on `a028c48` after CI went green; the GitHub release 0.1.7 with
  the zip; the record in `notes/wporg-submission.md`.
- Measured: integration (208), multisite (7), Release (17) green locally;
  SVN r3721108 by Maurice (13:31), before CI had finished; CI run
  36708160959 green on `a028c48` (9 jobs) afterwards. The plugin API
  reported 0.1.7 at once; the public download, an export of SVN
  `tags/0.1.7` and the GitHub release's zip hold the same files as the
  build (`diff -r` empty); the plugin page returns 200.
- Decided by Maurice: the push, the SVN commit (done by him), the tag and
  the release.

## 2026-09-30 — Draft SPEC-033: a dashboard summary

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: an opinion on three proposals for the free plugin (a front-end
  badge, a manual AI-disclosure field, a dashboard line); then "ja, stel
  SPEC-033 voor de dashboardregel op".
- Produced: `specs/SPEC-033-dashboard-summary.md` (draft): one dashboard
  widget with the counts of the SPEC-007 filters, each linked to its list.
- Measured: nothing yet; the cost of the counts on 10,000 attachments is an
  open question before `implemented`.
- Reasoned: that the badge and the manual field conflict with the readme's
  "adds no badges to your pages" and with showing only verdicts the
  verifier gave; that counting through `MediaSort::apply()` keeps every
  number equal to the list it links to; that neutral wording and no
  promotion follow from the facts and guideline 11.
- Decided by Maurice: to draft the dashboard line as SPEC-033. On the
  badge and the manual field he has not decided; approval of the spec is
  his.

## 2026-09-30 — Comment on WordPress/ai#1071

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: review a draft reply for WordPress/ai#1058 (prepared elsewhere);
  then "ja, zet het om naar een reactie voor #1071", "maak het iets minder
  AI-achtig", "wordt elk punt dat hij vraagt aangestipt?", "klopt de tekst
  helemaal?".
- Produced: the text of the comment, checked against its sources. Posted
  by Maurice: https://github.com/WordPress/ai/issues/1071#issuecomment-5913643908
- Measured: `gh` reads of WordPress/ai#1058, #1071, PR #459 (approved by
  dkotter, open, a rename to "Content Verification" requested on
  2026-09-29), libvips#4420 (experimental C2PA planned for 8.19; 8.18.7 is
  the latest release); the AI plugin's `Requires PHP: 7.4`; the verifier's
  `composer.json` (8.3, openssl, mbstring; sodium on 8.3 for Ed25519);
  `src/` has no bulk or row action.
- Reasoned: #1071 rather than #1058 as the place (it asks for help with
  exactly the verification step, and #459 only detects a manifest). Errors
  found in the drafts and corrected before posting: libvips#4233 does not
  exist (it is #4420); "pure PHP, no extensions"; verdict words that were
  neither the verifier's nor the plugin's; "not checked" versus "could not
  be checked"; a claim of running on real media libraries and of having
  built all three entry points, neither of which is true.
- Decided by Maurice: to offer the verifier to the AI plugin, the wording,
  and posting it himself; Tracefern not named.

## 2026-10-02 — Bundle c2pa-verifier 0.2.9

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "release 0.2.9 en pas ook de plekken aan waar deze wordt
  gebruikt".
- Produced: `composer.json` `^0.2.9`, `composer.lock` on v0.2.9;
  `MaintenanceCheckTest` expects v0.2.9; the WPCS baseline's verifier
  label v0.2.9 (counts unchanged); NOTES "Open" 4.
- Measured: `composer check` exit 0, 120 passed; `composer
  test:integration` 208 passed; `composer test:multisite` 7 passed;
  `composer test:release` 17 passed (AC4 against the unchanged baseline
  included); the built zip has 154 files, names v0.2.9 in
  `vendor/composer/installed.php` and holds no `requirements.php`.
- Reasoned: no SPEC-006 amendment, since the verifier's `src/` is byte for
  byte v0.2.8's (`git diff v0.2.8 v0.2.9 -- src/` empty in the verifier)
  and the build drops everything else of the package.
- Decided by Maurice: bundle 0.2.9. Push waits for his go.

## 2026-10-03 — SPEC-033 draft revised after review

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "laten we SPEC-033 doorlopen"; then "ja, verwerk de vier punten".
- Produced: four changes to the draft: every number (total and lines)
  from one `WP_Query` with the list's post statuses, so a trashed image
  counts nowhere; the total no longer from `ExistingImages::count()`
  (every post status, and 0 on a failed query); "Not checked" named as
  the filter's, which can differ from the settings page's count; the
  readme budget (93 bytes for the feature line and the changelog entry
  together). AC1 gains an old pending marker and a trashed image (total
  7); AC4 covers a failing total.
- Measured: `ExistingImages::count()` returns 0 when `get_var()` gives a
  non-number (`src/ExistingImages.php`); its `unchecked` mode excludes any
  pending marker, while `MediaSort::apply()` counts one older than
  `PENDING_FOR` as not checked; `wp_edit_attachments_query_vars()` sets
  `inherit`, plus `private` with `read_private_posts`
  (`wp-admin/includes/post.php` in wp-env's WordPress); `readme.txt`
  10,147 bytes.
- Reasoned: that the changelog needs no move (it keeps only the current
  version, so the new entry replaces 0.1.7's); a first remark said
  otherwise and was corrected before the edit.
- Decided by Maurice: the four changes. Approval of the spec still open.

## 2026-10-03 — Approve SPEC-033

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, zet SPEC-033 op approved".
- Produced: SPEC-033 status `approved`, approved by Maurice van Loon on
  2026-10-03.
- Measured: none.
- Reasoned: none.
- Decided by Maurice: approval of SPEC-033 as revised in `4d764fa`.

## 2026-10-03 — SPEC-033's tests, red

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, schrijf de tests".
- Produced: `tests/Integration/DashboardSummaryTest.php` (AC1 ×2, AC2 ×2,
  AC3, AC4 ×2, AC6) and SPEC-033 AC5 in `tests/Multisite/MultisiteTest.php`,
  all in group `SPEC-033`; helpers in `tests/Pest.php`:
  `dashboardWidget()` (dashboard screen, `wp_dashboard_setup` or
  `wp_network_dashboard_setup`, the widget found by its title "Content
  Credentials" and rendered), `summaryLines()`, `summaryTotal()`,
  `hrefs()`. The tests read a line as an `<li>` holding its label: the one
  markup choice they make that the spec leaves open.
- Measured: Integration group SPEC-033, 8 of 8 failed; Multisite group
  SPEC-033, 1 of 1 failed; every failure is the widget being absent
  (`dashboardWidget()` returns null). The oracle (`listedCounts()`, the
  list's own query vars and the plugin's filter on the main query) gives
  for AC1's library trusted 1, valid 0, invalid 1, ai 1, error 1, none 1,
  pending 1, unchecked 2, and 7 images listed; the same as the Author. A
  first run said pending 2, unchecked 1: the last `wp_insert_attachment`
  scheduled the queue again, and while it is scheduled every marker
  counts as pending (SPEC-017); the setup now unschedules it last. The
  helper, given a fake widget with the same title, read its total, counts,
  "—" and links, and returned null for a Subscriber. PHPStan and Pint
  pass.
- Reasoned: that core's `wp_dashboard_setup()` is better left out of the
  helper, since it asks wordpress.org about the browser and PHP version.
- Decided by Maurice: write the tests.

## 2026-10-03 — SPEC-033 built

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, bouw DashboardSummary".
- Produced: `src/DashboardSummary.php` (widget `tracefern_summary` on
  `wp_dashboard_setup` for `upload_files`; nine counts through one
  `WP_Query` each, with the list's post statuses and, per key,
  `MediaSort::apply()`; null on a database error; "—", a "could not be
  read" line, the "add up" sentence, "Check them" for `manage_options`
  when "Not checked" is above 0); registered in the main plugin file; the
  readme's "Sort and filter" line names the dashboard counts (readme
  10,184 bytes, 56 left for the release's changelog delta).
- Measured: Integration group SPEC-033 8 of 8 and Multisite 1 of 1 green;
  `composer check` (121 passed), `test:integration` 216, `test:multisite`
  8, `test:release` 17 (Plugin Check included). In WordPress's
  `WP_Query::set_found_posts()`, a query with no rows (a failed one too)
  runs no `FOUND_ROWS()`, so the failed query's error is still
  `$wpdb->last_error` when `query()` returns.
- Corrected in the tests after they were red, none in what they require:
  AC3's text said "PNG and WebP images yet" where the spec says "PNG or
  WebP"; `summaryTotal()` now also reads the singular ("1 … image");
  AC4's link check used `??`, which reads a null href as missing.
- Reasoned: a stale `$wpdb->last_error` (a cache plugin answering the
  query without the database) can only turn a count into "—", never into
  a wrong number.
- Open: the timing on 10,000 attachments (SPEC-033's open question), a
  blocker for `implemented`.
- Decided by Maurice: build it.

## 2026-10-03 — SPEC-033's cost measured on 10,000 and 100,000 images

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, doe de meting".
- Produced: `notes/spec033-dashboard-cost.md`.
- Measured: one dashboard view (median of 10, object cache flushed each
  time) 51.8, 49.9 and 50.4 ms at 10,019 images; 1,866 ms at 100,019;
  core's "At a Glance" 1.1 ms and "Activity" 1.7 ms. Per count, and
  EXPLAIN: each state count scans all of `wp_postmeta` with a temporary
  table and filesort. By hand: `orderby none` saves 9 %; one grouped
  state query takes 299–354 ms for all five states instead of about
  1,250 ms, with the same numbers.
- Reasoned: at 10,000 the view is at the spec's 50 ms threshold, at
  100,000 far above it, so the spec's rule calls for an amendment; the
  grouped query alone would leave about 0.9 s (an estimate, added up).
- Decided by Maurice: the measurement. What to do with it is open.

## 2026-10-03 — SPEC-033 amendment 1 proposed: a cache, one state query

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, schrijf amendement 1 met cache en gegroepeerde query".
- Produced: SPEC-033 amendment 1 (proposed): a per-site transient
  `tracefern_summary` emptied on every meta or attachment change the
  plugin can see, stale on its own when the youngest fresh pending marker
  passes `PENDING_FOR` or the queue's state changes, one hour as the
  bound for changes it cannot see; the five state counts in one grouped
  query; AC4 widened, AC7–AC9 new; rows for them in Traceability.
- Measured: every write of the keys the counts read goes through
  `update_post_meta`, `delete_post_meta` or `delete_post_meta_by_key`
  (`src/Index.php`, `src/UploadHook.php`); `uninstall.php` and
  `UploadHook::deactivate()` are where the transient must go.
- Reasoned: that a pending marker turns into "Not checked" by time alone,
  so a cache emptied only on writes would drift from the filter; hence
  the stored deadline.
- Decided by Maurice: the direction (cache plus grouped query). Approval
  of the amendment open.

## 2026-10-03 — SPEC-033 amendment 1 approved; its tests, red

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord met amendement 1, schrijf de tests".
- Produced: amendment 1 marked approved; in
  `tests/Integration/DashboardSummaryTest.php` AC4 (amendment 1), AC7, AC8
  (eight changes: an upload checked, an entry changing state, an
  attachment trashed, one deleted, a pending marker set, the queue
  scheduled, the queue unscheduled, a fresh marker passing `PENDING_FOR`
  after 3 s), AC9 (deactivation, uninstall); in
  `tests/Multisite/MultisiteTest.php` AC9 for network deactivation.
  Helpers: `summaryCacheExists()` (the transient's row in the options
  table), `listedTotal()`, `viewWithQueryCount()`, `shownAndListed()`.
- Measured: Integration group SPEC-033 12 failed, 8 passed (the eight
  from before the amendment); Multisite 1 failed, 1 passed. The reasons:
  the five state lines show numbers where the broken grouped query should
  give "—"; a second view ran 9 counting queries, not 0; no
  `_transient_tracefern_summary` row after a view (AC8, AC9);
  `before [0, 0]` on the network. PHPStan and Pint pass.
- Reasoned: AC8 compares the widget with the oracle before and after
  each change, and also requires the cache to exist after the first view;
  without that requirement it would pass with no cache at all.
- Decided by Maurice: amendment 1, and writing its tests.

## 2026-10-03 — SPEC-033 amendment 1 built and measured

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, bouw de cache en de gegroepeerde query".
- Produced: in `DashboardSummary` the transient `tracefern_summary` (one
  set of counts per set of post statuses, the queue's state, a stale-at
  moment, one hour expiry, nothing stored when a count failed),
  `forget()` on `added_post_meta`/`updated_post_meta`/`deleted_post_meta`
  for the three keys and on `clean_post_cache` for attachments, the
  grouped state query; `UploadHook::deactivate()` and `uninstall.php`
  delete the transient; SPEC-005 amendment 2 (follows from SPEC-033
  amendment 1); `emptyTestEnvironment()` deletes the transient (its rows
  go without hooks); the pre-amendment AC4 line test now breaks the AI
  line, as the error line no longer has its own query; SPEC-033 amendment
  2 proposed (the oldest fresh marker, not the youngest, sets the
  stale-at moment; built that way).
- Measured: SPEC-033 groups 20 + 2 green; `composer check` 121,
  `test:integration` 228, `test:multisite` 9, `test:release` 17 (before
  the `COUNT(*)` change; the SPEC-033 groups again after it). First view
  36–37 ms at 10,019 images and 989 ms at 100,019; cached view 0.3 ms at
  both. `COUNT(DISTINCT post_id)` 992 ms against `COUNT(*)` 371 ms at
  100,000; 0 attachments with two state rows. In
  `notes/spec033-dashboard-cost.md`.
- Reasoned: that the plugin cannot write two state rows for one
  attachment; that a change landing while a view counts can leave
  numbers that lag until the next change or the hour, since the view
  stores what it counted after the change emptied the cache.
- Decided by Maurice: build amendment 1. Amendment 2 awaits approval.

## 2026-10-03 — SPEC-033 amendment 2; SPEC-033 implemented

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord met amendement 2, schrijf de test".
- Produced: amendment 2 approved; the test "AC8 (amendment 2): the oldest
  fresh marker, not the youngest, ends the cache" (two fresh markers,
  `PENDING_FOR` − 2 s and 60 s old); Traceability filled; status
  `implemented`.
- Measured: with the stale-at query switched by hand to the youngest
  marker (`MAX`), the test fails (`pending 2, unchecked 0` shown where the
  filter lists `1, 1`); with the built `MIN` it passes, and the SPEC-033
  group is 21 of 21; `git diff -- src` empty afterwards. Before the
  commit: `composer check` 121, `test:integration` 229,
  `test:multisite` 9, `test:release` 17 (rerun alone: a second run
  started while the first was still building had removed its build
  folder, so both were void).
- Reasoned: none.
- Decided by Maurice: amendment 2.

## 2026-10-03 — Prepare 0.1.8

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, bereid 0.1.8 voor"; then "ga verder met 0.1.8".
- Produced: version 0.1.8 in the plugin header and `Stable tag`; the
  changelog entry for 0.1.8 (the dashboard box, c2pa-verifier 0.2.9)
  replaces 0.1.7's.
- Measured: `readme.txt` 10,172 bytes (limit 10,240); the new changelog
  line 143 bytes against 155 for the old; no other "0.1.7" in shipped
  PHP, text or JSON files. `php tools/maintenance-check.php`: no report,
  exit 0 (WordPress, trust lists and verifier current).
- Reasoned: none.
- Decided by Maurice: release 0.1.8.

## 2026-10-03 — Release 0.1.8

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, push maar"; "svn commit is gedaan"; "ja, maak de tag en de
  GitHub-release".
- Produced: push of `main` to `5401874`; the SVN working copy (trunk from
  the build, `tags/0.1.8`), committed by Maurice as r3726234; annotated
  tag `v0.1.8` on `5401874`; GitHub release 0.1.8 with the zip; the
  record in `notes/wporg-submission.md` §5.
- Measured: CI run 37120790249 green on `5401874` (9 jobs); plugin API
  0.1.8 at 12:16 GMT; the public download, an export of SVN `tags/0.1.8`
  and the GitHub release's zip all hold the files of the build (zip
  SHA-256 `9f620094…41258921` on GitHub equal to `build/submitted/`);
  page 200.
- Reasoned: none.
- Decided by Maurice: the push, the SVN commit, the tag and the release.

## 2026-10-05 — Prepare 0.1.9: c2pa-verifier 0.3.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, zet de plugin op 0.3.0"; "akkoord, keur amendement 11
  goed en voer 1–3 uit".
- Produced: `composer.json` `^0.3.0` and the lock (v0.2.9 → v0.3.0);
  `tests/Unit/MaintenanceCheckTest.php` (the locked version); SPEC-006
  amendment 11 and `tests/wpcs-verifier-baseline.json` (634 → 695
  `ExceptionNotEscaped`, 5 → 6 `obfuscation_base64_encode`); version 0.1.9
  in the plugin header and `readme.txt`, with its changelog; `NOTES.md`.
  Audio and video stay out of scope: the plugin checks JPEG, PNG and WebP.
- Measured: `composer check` (121 passed); `composer test:release` with the
  bump in a temporary local commit, reset after: 16 passed, AC4 failed on
  exactly the two counts above; the WPCS findings per file on `git archive`
  of v0.2.9 and v0.3.0 (`src/Cli` removed, as the build does): RIFF 0 → 38,
  WebP 26 → 0, ID3 0 → 36, `Cose/PublicKey.php` 7 → 20 and one
  `base64_encode`; the new messages quote file bytes only through
  `Bytes::hex` or `Bytes::printable`; the verifier bundled by every plugin
  tag (`git cat-file -p <tag>:composer.lock`): v0.2.5 or later in all, so
  the name-constraint fix concerns every earlier version. The changelog's
  first wording put `readme.txt` at 10,370 bytes, over the 10,240 that
  `ReadmeTest` holds it to; shortened to 10,228 before the commit.
  On `8e329cf`: `composer check` (121 passed), `composer test:release` (17
  passed, the zip built from that commit), `composer test:integration`
  (229 passed) and `composer test:multisite` (9 passed).
- Reasoned: that an image damaged before its store now reaches
  `Outcome::fromReport()` with `hasManifest` false and a failure, which
  SPEC-015 already maps to the error "unreadable".
- Decided by Maurice: amendment 11 after his review; prepare 0.1.9. Push,
  tag and the WordPress.org release wait for his word.

## 2026-10-05 — Release 0.1.9

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push de plugin"; "akkoord, maak de SVN-commit klaar";
  "svn commit is gedaan"; "akkoord, maak de tag en de GitHub-release als
  CI groen is".
- Produced: push of `main` to `4b2a6e4`; the build kept in
  `build/submitted/`; a fresh SVN working copy (trunk from the build, five
  new files added, `tags/0.1.9`), committed by Maurice as r3729107;
  annotated tag `v0.1.9` on `4b2a6e4`; GitHub release 0.1.9 with the zip;
  the record in `notes/wporg-submission.md` §5.
- Measured: CI run 37326423835 green on `4b2a6e4` (9 jobs) before the tag;
  `diff -r` of the build against `trunk/` empty before the commit; plugin
  API 0.1.9 at 14:47 GMT; the public download, an export of SVN
  `tags/0.1.9` and the GitHub release's zip all hold the files of the
  build (zip SHA-256 `175b9c7f…7f9ec1de` on GitHub equal to
  `build/submitted/`); page 200.
- Reasoned: none.
- Decided by Maurice: the push, the SVN commit, the tag and the release.

## 2026-10-05 — 0.1.9's changelog line corrected (readme only)

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "maar ik zie bij de plugin dat de readme voor de gebruikers op de
  plugin site niet actueel is"; "audio bijv"; "akkoord, beide: eerst de
  changelog-regel, dan audio meten".
- Produced: `readme.txt` (the 0.1.9 line now names the label "Could not be
  checked"); the same file in the SVN working copy's `trunk/` and
  `tags/0.1.9/`, for Maurice to commit; `notes/wporg-submission.md` §5.
- Measured: the live `trunk/readme.txt` equal to the repository's before
  the change; the plugin page and API on 0.1.9; `src/Display.php` shows
  "Could not be checked" for an error, with "the file could not be read"
  as its reason; `readme.txt` 10,231 bytes; `composer check` (121). The
  bundled C2PA trust list is still upstream's latest (`99927ca`,
  2026-08-14). The FAQ's "Video and audio are not checked" is true of the
  plugin; whether it should check audio is a separate question, measured
  next.
- Reasoned: none.
- Decided by Maurice: correct the line, then measure audio.

## 2026-10-05 — Audio measured; SPEC-034 drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, beide: eerst de changelog-regel, dan audio meten";
  "akkoord, schrijf de spec voor audio als draft".
- Produced: `specs/SPEC-034-audio.md` (draft): WAV, MP3 and FLAC checked
  as images are, AVI and other formats left alone, extracted cover art
  keeping its own verdict with its origin named, the readme updated.
- Measured: in the test environment (WordPress 7.1.2, PHP 8.3, wp-env),
  the verifier v0.3.0's signed WAV, MP3, FLAC and AVI fixtures through
  `wp media import`: all four allowed by default (`audio/wav`,
  `audio/mpeg`, `audio/flac`, `video/avi`), each stored byte for byte
  (SHA-256 equal), only metadata read, nothing stored by the plugin. An
  MP3 built with an `APIC` cover (the signed JPEG fixture) made a second,
  JPEG attachment, byte for byte the cover, linked by the audio's
  `_thumbnail_id`; the plugin queued and ran its image check on it
  ("Valid", the test signer) while the MP3 stayed "not checked". The
  test attachments were deleted afterwards. The image-only limit lives in
  `UploadHook::MIME_TYPES`, used everywhere but `ExistingImages`, which
  has the three types as fixed SQL placeholders.
- Reasoned: that the browser and REST uploads treat audio as WP-CLI does
  (the spec's tests are to measure it).
- Decided by Maurice: measure audio, then draft the spec. The spec waits
  for his approval.

## 2026-10-05 — SPEC-034 approved; AC4 measured before its test

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, keur SPEC-034 goed en volg je voorstellen".
- Produced: SPEC-034 `approved`, with Maurice's decisions on its three open
  questions (no size cap; "files" where audio is included; the name stays
  for now).
- Measured: before writing AC4's test, four damaged audio files through
  the verifier v0.3.0's `bin/c2pa-verify`: a signed WAV cut 100 bytes into
  its `C2PA` chunk and a signed MP3 cut inside its tag both have a
  manifest (`Invalid`, `general.error`), which the plugin shows as "Does
  not verify"; a WAV whose RIFF size is 2 and a 10-byte WAV head have none
  (`general.error`; `wav` and `unknown`), which the plugin shows as "Could
  not be checked" (`unreadable`, `unsupported`). AC4 as approved names the
  first kind for "Could not be checked": an amendment is proposed.
- Reasoned: none.
- Decided by Maurice: approve SPEC-034 and its proposals.

## 2026-10-05 — SPEC-034 amendment 1; its tests, red

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, keur amendement 1 goed en schrijf de tests".
- Produced: SPEC-034 amendment 1 (AC4 as measured); the verifier v0.3.0's
  audio fixtures and its signed AVI in `tests/Fixtures/` with their
  source in the README; `tests/Integration/AudioTest.php` (AC1–AC7) and a
  test in `tests/Unit/ReadmeTest.php` (AC8), with the test column of the
  Traceability.
- Measured: `pest --testsuite=Integration --group=SPEC-034`: 13 failed,
  3 passed. The 13 fail because nothing is stored for audio (null where
  `none` or `error` is expected; arrays not identical; the column and the
  dashboard count without audio). The 3 that pass are AC5, a guard that
  must stay green. AC5's Ogg first failed for the wrong reason: WordPress
  refused the 64 zero bytes behind `OggS` as not audio; a first page with
  a Vorbis identification header is read as `audio/ogg` (measured with
  `finfo` in the container) and imports. `pest --testsuite=Unit`: 1 failed
  (AC8), 121 passed. PHPStan and Pint clean.
- Reasoned: AC7's "the audio's details do not show the cover's verdict"
  is an absence, green today because the audio shows nothing; it becomes
  meaningful once audio has a verdict.
- Decided by Maurice: amendment 1; write the tests.

## 2026-10-05 — Wording amendments (SPEC-025, SPEC-031, SPEC-033); tests red

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, stel de teksten en de amendementen voor"; "akkoord,
  keur de amendementen goed en test alles goed".
- Produced: SPEC-025 amendment 2 (the short description names audio),
  SPEC-031 amendment 3 ("files" in the Existing files section, its
  messages and the readme), SPEC-033 amendment 3 (the widget counts and
  names the six formats); the tests that quote these texts updated, and
  new ones for the texts no test quoted (progress, finish, the
  explanation, the trust notice, the widget's note); `httpUpload()` takes
  a Content-Type; SPEC-034 AC1 also through the browser's two routes
  (REST and async-upload).
- Measured: a draft of `readme.txt` with every change, in the scratchpad:
  10,155 bytes (limit 10,240), short description 141 characters (limit
  150). `pest --testsuite=Unit`: 5 failed, 118 passed; `pest
  --testsuite=Integration`: 32 failed, 216 passed. Every failure is the old
  wording or audio with nothing stored. PHPStan and Pint clean.
- Reasoned: none.
- Decided by Maurice: the texts, the three amendments, version 0.2.0.

## 2026-10-05 — SPEC-034 built: WAV, MP3 and FLAC; 0.2.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, keur de amendementen goed en test alles goed".
- Produced: `UploadHook::MIME_TYPES` with `audio/wav`, `audio/x-wav`,
  `audio/mpeg` and `audio/flac`; `ExistingImages` counting and walking all
  seven types; `MediaScreens::coverLine()` ("Cover of …" on an image
  WordPress made from cover art, at most three titles, escaped); the texts
  of SPEC-025, SPEC-031 and SPEC-033 amendments; `readme.txt` (10,155
  bytes) and the plugin header at 0.2.0; SPEC-034 `implemented`, its
  Traceability, and rows in SPEC-031's and SPEC-033's.
- Measured: `composer check` (123 passed); `pest --testsuite=Integration`
  (250 passed), `composer test:multisite` (9) and `composer test:release`
  (17, after the fix below), each run again on the final commit. Two failures on the way, both
  found by the suites: the widget test's `\bfile\b` met no word boundary
  in `visibleText()` (a test fault; the widget was right), and Plugin
  Check counted one replacement in `$wpdb->prepare()` where the seven
  types were spread from the constant (`ReplacementsWrongNumber`); they
  are named variables now, as the three were. The shared-cover test was
  written after the code: with the list cut to two titles on purpose it
  failed for four files, and passed again once restored.
- Reasoned: none.
- Decided by Maurice: the amendments; test everything.

## 2026-10-05 — SPEC-034: the gaps closed before the release

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "Heb je nu alles goed getest?"; "akkoord, doe eerst punten 1–4
  en 6".
- Produced: tests for audio under trust settings that hold the signer
  ("Verified", WAV, MP3, FLAC), for WAV and FLAC through the browser's two
  upload routes, for the AI label on audio, and for "Changed since its
  check" and "Changed after upload" on audio; a fixture
  (`tracefern-ai-generated.mp3`, signed with c2patool's public test key,
  `trainedAlgorithmicMedia`) with its README row; SPEC-034's Traceability.
- Measured: `pest --testsuite=Integration --group=SPEC-034`: 30 passed.
  The new tests passed at once, the behaviour being built; with the four
  audio types removed from `UploadHook::MIME_TYPES` on purpose, all ten
  failed, and passed again once restored. One expectation was too narrow:
  after an overwritten audio file is checked again, the column also says
  "Changed after upload", as for an image (SPEC-014 AC4 with SPEC-028).
  The fixture: `Valid` with the AI claim here and in both `c2patool`
  versions; no key text in it. In Chrome, on the test site (WordPress
  7.1.2): the list view (audio with verdicts, the AI label, the cover as
  its own image), the grid view's details of the cover ("Cover of
  cover") and of the AI MP3, the dashboard widget (7 files: 5 intact, 1
  AI, 2 none) and the Existing files section, all as the tests say.
- Reasoned, not tested: audio offloaded to cloud storage (SPEC-032) and
  on multisite, and a very large WAV on a slow host; the same code paths
  as images and the interruption test stand for them.
- Found: "Cover of cover" reads oddly when the audio's title is a file
  name; quotes around the title would help (a proposal, not built).
- Decided by Maurice: close points 1–4 and 6 before the release.

## 2026-10-05 — The cover's audio titles quoted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, voeg de aanhalingstekens toe en push daarna".
- Produced: `MediaScreens::coverLine()` quotes each title through a
  translatable `“%s”` (`esc_html_x`, context "a quoted audio title"), so
  "Cover of “cover”" reads as a title; the AC7 tests expect the quotes.
- Measured: the three cover tests red first (the old wording), then
  `pest --testsuite=Integration --group=SPEC-034` 30 passed; `composer
  check`; `composer test:release` (Plugin Check on the build).
- Reasoned: none.
- Decided by Maurice: add the quotes, then push.

## 2026-10-05 — An update from 0.1.9 tested; SPEC-033 amendment 4

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "wat is je advies"; "akkoord, doe eerst de update-test"; "akkoord,
  keur amendement 4 goed en voer het uit".
- Produced: SPEC-033 amendment 4 (AC9): the kept counts record the formats
  they counted, and counts kept without them, or for other formats, are
  counted again; its test; `DashboardSummary::counts()`.
- Measured: in the release environment (WordPress 7.1.2, PHP 8.3, WP_DEBUG
  on), the released 0.1.9 zip with a JPEG and a WAV, MP3 and FLAC
  uploaded and checked, then updated in place to the 0.2.0 build of
  `5b3cd4c`. Before the update: the image Valid, the audio "not checked"
  with an empty column, one file counted. Right after: the image's check
  untouched, the audio "Not checked" in the column, Existing files "4, 3
  never checked", but the widget still 1 file and 0 "Not checked": the
  counts 0.1.9 had kept (up to an hour). After "Check files that were
  never checked": the three audio files checked (Valid, Valid, none), the
  image left alone, the widget right. No PHP warning. The new test red
  first (`TOTAL:0`, the kept total), then SPEC-033's 24 tests green.
  The update repeated with the fixed build (`e37b57d`), 0.1.9's kept
  counts in place: right after the update the widget showed 4 files, 3
  "Not checked", as the Media Library did; after the button the three
  audio files were checked (Valid, Valid, none) and the image left alone.
  (A first try of this repeat failed in the helper script, a leading comma
  in its ID list, and was run again from the start.) On `e37b57d`:
  `composer check` (123), integration (262), multisite (9), release (17).
- Reasoned: none.
- Decided by Maurice: amendment 4.

## 2026-10-05 — Two dashboard tests given room on a slow runner

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, pas de marge aan en push daarna".
- Produced: SPEC-033's AC8 dataset "a fresh marker passes PENDING_FOR" and
  "AC8 (amendment 2)" set their pending marker 10 seconds before it turns
  "Not checked" (was 2) and wait 11 seconds (was 3). Tests only; what they
  check is unchanged.
- Measured: CI run 37357247672 on `97ff493`: every job green but
  integration on PHP 8.5, where that AC8 dataset failed before its change
  (one file "pending" in the list, "Not checked" in the widget): each case
  of the test takes 5 to 8 seconds on that runner, so the two-second
  window passed between the two views. The same test passed on PHP 8.3 and
  8.4 in that run, locally, and in every earlier run; it is the only
  failed run of the last 40. The "1 warning" was there in the two green
  runs before. Locally: SPEC-033's 24 tests green with the new margins.
- Reasoned: that the amendment-4 change (one array comparison) does not
  bear on the timing.
- Decided by Maurice: widen the margin, then push.

## 2026-10-05 — Release 0.2.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, zet release 0.2.0 klaar"; "svn commit is gedaan";
  "akkoord, maak de tag en de GitHub-release"; "akkoord, leg de release
  vast en zet alles uit".
- Produced: the build of `2d382c1` kept in `build/submitted/`; a fresh
  SVN working copy (trunk from the build, `tags/0.2.0`), committed by
  Maurice as r3729555; annotated tag `v0.2.0` on `2d382c1`; GitHub release
  0.2.0 with the zip; the record in `notes/wporg-submission.md` §5.
- Measured: CI run 37360301784 green on `2d382c1` before the build;
  `diff -r` of the build against `trunk/` empty; the plugin page on 0.2.0
  at once, the API and the download after their caches (asked past them:
  0.2.0, 19:19 GMT); the public download, an export of SVN `tags/0.2.0`
  and the GitHub release's zip all hold the files of the build (SHA-256
  `d2e1a573…0156f6ed` on GitHub equal to `build/submitted/`); page 200.
- Reasoned: none.
- Decided by Maurice: the release, the SVN commit, the tag and the
  GitHub release.

## 2026-10-06 — SPEC-035 (draft): check GIF uploads

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, volg je advies: B" (the plugin to c2pa-verifier 0.4.0,
  with GIF uploads checked).
- Produced: `specs/SPEC-035-gif.md` (draft), with amendments it proposes to
  SPEC-001 AC5 and SPEC-015 AC1.
- Measured: in the development environment (WordPress 7.1.2, PHP 8.3,
  Imagick), three signed GIFs imported with `wp media import`: the
  verifier's `fixture-signed.gif`, an animated GIF and a 3000×300 GIF (both
  signed with `c2patool` 0.27.22 and the public test certificate): every
  original unchanged (SHA-256 equal), `image/gif`, no plugin entry; the
  large one attached as `-scaled.gif` with the original kept as
  `original_image`, and the `-scaled` copy carries no manifest
  (c2pa-verifier: `has_manifest` false). The verifier's verdicts on the
  five GIF fixtures the spec names. The three uploads deleted afterwards.
- Reasoned: that the browser's upload routes treat a GIF as `wp media
  import` does; that the "not a JPEG, PNG or WebP" texts are stale since
  0.2.0 (read in `Display` and `RecheckCommand`); that SPEC-015 AC1's GIF
  bytes stop being an unknown format under c2pa-verifier 0.4.0.
- Decided by Maurice: check GIF uploads (option B).

## 2026-10-06 — SPEC-035 approved; its tests, red

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, keur SPEC-035 goed met de drie voorstellen".
- Produced: SPEC-035 `approved` with Maurice's decisions on its three open
  questions (0.3.0; the general texts; no cap) and its Traceability's test
  column; `tests/Integration/GifTest.php` (12 tests); SPEC-001 AC5's GIF
  dataset made a BMP (`UploadTest`), SPEC-015 AC1's GIF bytes made a BMP's
  and its expected text the new one (`RobustnessTest`); `ReadmeTest`
  SPEC-035 AC9; seven GIF fixtures with their rows in
  `tests/Fixtures/README.md` (five copied from c2pa-verifier v0.4.0, one
  large GIF signed for this spec with `c2patool` 0.27.22 and the public
  test certificate, `Valid` in 0.27.22 and 0.28.1).
- Measured: the test environment, c2pa-verifier still 0.3.0 in `vendor/`:
  `GifTest` 9 failed (AC1–AC6: no entry stored; AC7: the old WP-CLI
  warning), 3 passed (AC8, a guard, green before and after);
  `RobustnessTest` AC1 failed on the old reason text; SPEC-001 15 passed
  (the BMP dataset a guard); `ReadmeTest` SPEC-035 AC9 failed (no GIF in
  the readme). Pint and PHPStan pass.
- Reasoned: none.
- Decided by Maurice: SPEC-035 approved with the three proposals.

## 2026-10-06 — Check GIF uploads (SPEC-035); 0.3.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, bouw het".
- Produced: `UploadHook::MIME_TYPES` with `image/gif`; c2pa-verifier
  `^0.4.0` (lock on v0.4.0); the `unsupported` reason in `Display` and the
  skip warning and `--all`/`--unchecked` help of `RecheckCommand` without a
  list of formats; GIF in the format lists of `DashboardSummary` and
  `SettingsPage`; comments in `UploadHook`; `ExistingImages` naming eight
  types; `readme.txt` (GIF in the description, the steps and the FAQ; the
  0.3.0 changelog; stable tag) and the plugin header at 0.3.0; SPEC-035
  `implemented`; SPEC-006 amendment 12 (proposed, awaiting review) with
  the WPCS baseline at 721 and `MaintenanceCheckTest` on v0.4.0; tests:
  the format-list texts with GIF (`ExistingImagesTest`,
  `DashboardSummaryTest`, the widget helper), a dataset for the kept
  counts of 0.2.0, and a guard that `ExistingImages` names every type.
- Measured: the full integration suite first gave 3 failures. Two were the
  dashboard's kept-types test, which listed the types of 0.2.0; one,
  SPEC-034 AC6, was a real fault: `ExistingImages` took the types by
  position (`[$jpeg, $png, $webp, …] = UploadHook::MIME_TYPES`) with seven
  placeholders, so with GIF third FLAC fell out of "Check files that were
  never checked" and its count. The guard test was seen red (7, not 8)
  before the fix. Then: Unit 125 passed, Integration 275 passed, Multisite
  9 passed; Pint and PHPStan pass. The WPCS findings on the verifier's
  `src/` at v0.3.0 and v0.4.0, per file (26 more `ExceptionNotEscaped`).
  The release suite could not build before this commit (the build
  archives HEAD, whose `composer.json` still asked for `^0.3.0`); on the
  commit, 17 passed (the build, Plugin Check, the WPCS baseline).
- Reasoned: none.
- Decided by Maurice: build SPEC-035.

## 2026-10-06 — SPEC-006 amendment 12 approved; 0.3.0 tested by hand

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, keur amendement 12 goed en test de plugin goed".
- Produced: SPEC-006 amendment 12 marked approved.
- Measured, beyond the suites, in the release environment (WordPress
  7.1.2, PHP 8.3) with the built zip of `924580c` (plugin 0.3.0, bundled
  c2pa-verifier `v0.4.0` at `324acf4` per `vendor/composer/installed.php`):
  - seven fixtures imported with WP-CLI: the signed GIF `Valid`, the
    unsigned `none`, the flipped `Invalid` (`assertion.dataHash.mismatch`),
    the one cut in its block `Invalid` (`general.error`), the broken block
    `error` / `unreadable`, the large GIF `Valid` on its original
    (attached as `-scaled.gif`), the signed FLAC `Valid`;
  - the upgrade: plugin 0.2.0 installed from wordpress.org, a signed GIF
    uploaded under it (no entry, not counted), then the 0.3.0 zip over
    it: the dashboard counts again (12 files), "never checked" is 1, `wp
    tracefern check --unchecked --dry-run` lists that GIF, the check gives
    `Valid`, "never checked" is 0;
  - two GIFs uploaded through `wp-admin/media-new.php` in Chrome: checked
    in the background, the column shows "Intact: signer not trusted" and
    "Does not verify"; the dashboard widget reads "14 JPEG, PNG, GIF,
    WebP, WAV, MP3 and FLAC files" with lines 8 + 3 + 1 + 2 = 14.
  The test's attachments were deleted afterwards.
- Reasoned: none.
- Decided by Maurice: amendment 12 approved.

## 2026-10-06 — Pint on the guard test

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push de plugin en zet hetzelfde antwoord op #157".
- Produced: `tests/Unit/ExistingImagesTest.php` as Pint formats it (an
  imported `UploadHook`, operator spacing).
- Measured: CI run 37454054623 on `578cec4` failed `composer check` on
  PHP 8.3, 8.4 and 8.5 at `pint --test`: the guard test added during the
  build was never linted, because only the test suites were run after it
  (Pint had passed before it was written). Locally `composer check` now
  passes (Pint, PHPStan, 125 unit tests). The same run's release job
  failed on Playground's blueprint step: "Could not download
  https://playground.wordpress.net/wp-cli.phar" (outside this repository;
  locally the release suite passed, 17 tests). Integration on PHP 8.3,
  8.4, 8.5 and multisite passed.
- Reasoned: none.
- Decided by Maurice: push.

## 2026-10-06 — Release 0.3.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, zet release 0.3.0 klaar"; "svn commit is gedaan";
  "akkoord, maak de tag en de GitHub-release".
- Produced: the build of `2d40bcd` kept in `build/submitted/`; a fresh SVN
  working copy (trunk from the build, `tags/0.3.0`), committed by Maurice
  as r3730701; annotated tag `v0.3.0` on `2d40bcd`; GitHub release 0.3.0
  with the zip; the record in `notes/wporg-submission.md` §5.
- Measured: the Release suite (17) on the build; `diff -r` of the build
  against `trunk/` empty; SVN `tags/0.3.0` exported and equal to the build;
  the plugin API on 0.3.0 (last updated 11:43 GMT) and the page on 0.3.0;
  the public download equal to the build; the GitHub release's zip
  SHA-256 `c2d2af58…54c358b2`, equal to the build, its files equal to SVN
  `tags/0.3.0`.
- Reasoned: none.
- Decided by Maurice: the release, the SVN commit, the tag and the GitHub
  release.

## 2026-10-07 — SPEC-036 (plain-text uploads) drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "voeg tekst toe aan de WordPress-plugin"; after the explanation,
  "akkoord met variant A en de meting" (text files in the Media Library,
  not text in posts), then "ja, schrijf SPEC-036".
- Produced: `specs/SPEC-036-plain-text.md` (draft): eight acceptance
  criteria, four open questions with proposals.
- Measured: in wp-env (WordPress 7.1, PHP 8.3, plugin 0.3.0):
  `get_allowed_mime_types()` (`txt|asc|c|cc|h|srt` → `text/plain`, also
  `text/csv`, `text/vtt`); `wp_check_filetype_and_ext()` and `finfo` on the
  verifier's text fixtures (all `text/plain`), on its UTF-16LE text
  (`application/octet-stream`, refused) and on a Latin-1 text and the
  signed text with `FF` appended (`text/plain`); four texts imported with
  `wp media import`: `text/plain`, bytes unchanged, metadata `filesize`
  only, nothing stored by the plugin; two served over HTTP: the same bytes,
  `Content-Type: text/plain`.
- Reasoned: that the browser's routes treat a text as the import does.
- Decided by Maurice: plain-text uploads (variant A); measure first.

## 2026-10-07 — SPEC-036 approved; its tests, red

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord met alle voorstellen".
- Produced: `specs/SPEC-036-plain-text.md` (approved, the four decisions,
  Traceability rows for the tests); `tests/Integration/TextTest.php`; a
  SPEC-036 test in `tests/Unit/ReadmeTest.php`; `cliReport()` and
  `expectedEntry()` in `tests/Pest.php` can pass `--text`; five text
  fixtures from c2pa-verifier v0.5.0 and their row in
  `tests/Fixtures/README.md`.
- Measured: the SPEC-036 group in the test environment: 8 integration
  tests red (no result stored for a text) and 3 guards green (AC5, AC7, as
  intended); the readme test red.
- Decided by Maurice: every open question as proposed (text on by default;
  the reader only for `text/plain`; all of `text/plain`; plugin 0.4.0).

## 2026-10-07 — SPEC-036 built: plain-text uploads checked

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build SPEC-036 (approved earlier); "akkoord met beide
  amendementen" (SPEC-006 amendment 13, SPEC-025 amendment 3).
- Produced: `text/plain` in `UploadHook::MIME_TYPES`; `Checker::check()`
  takes a text flag, which `UploadHook::checkAndStore()` sets from the
  attachment's type, and builds the verifier with its text reader only
  then; `ExistingImages` names nine types; c2pa-verifier `^0.5.0`
  (`composer.json`, `composer.lock`); `readme.txt` (short description,
  description, FAQ; two lines shortened to stay under 10,240 bytes);
  SPEC-006 amendment 13 and `tests/wpcs-verifier-baseline.json`;
  SPEC-025 amendment 3 and its test; `MaintenanceCheckTest` reads
  `v0.5.0`; the dashboard test's format list names `text/plain`, with a
  dataset for 0.3.0's formats; SPEC-036 implemented with its Traceability.
- Measured: the `ExistingImages` guard red with the ninth type in the
  constant, green after; the SPEC-036 group green (11 integration, the
  readme test); WPCS security sniffs on v0.4.0 (the baseline's counts
  exactly) and v0.5.0 (`ExceptionNotEscaped` 721 → 744, `fread` 2 → 4, all
  in the new text reader); `composer check` (126); the full integration
  suite (283 passed, 3 red on the dashboard test's pinned format list,
  then that test's 4 datasets green).
- Decided by Maurice: the two amendments.

## 2026-10-07 — Release 0.4.0 prepared; the format labels name text

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, zet release 0.4.0 klaar".
- Produced: version 0.4.0 in the plugin header and `Stable tag`; the
  changelog's 0.4.0 entry (10,224 bytes, 16 below the readme test's limit:
  the next release must move text out first). Found while preparing: the
  dashboard and the settings page counted text files but still labelled
  them "JPEG, PNG, GIF, WebP, WAV, MP3 and FLAC files", which SPEC-036 AC6
  missed; now "…, FLAC and text files" (`DashboardSummary`, `SettingsPage`),
  and their three tests follow (`ExistingImagesTest`, `DashboardSummaryTest`,
  `tests/Pest.php`).
- Measured: the settings-page label test red with the new expectation,
  green after the source; `composer check` (126).
- Decided by Maurice: release 0.4.0.

## 2026-10-07 — Release 0.4.0

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, push de commit"; "svn commit is gedaan"; "ja, maak de tag en
  de GitHub-release"; "ja, leg de release vast en push".
- Produced: the build of `d1627b0` kept in `build/submitted/`; a fresh SVN
  working copy (trunk from the build, `tags/0.4.0`), committed by Maurice
  as r3732283; annotated tag `v0.4.0` on `d1627b0`; GitHub release 0.4.0
  with the zip; the record in `notes/wporg-submission.md` §5.
- Measured: CI run 37601161239 on `d1627b0` (9 jobs green); `diff -r` of
  the build against `trunk/` and `tags/0.4.0` empty; the plugin API on
  0.4.0 (09:53 GMT); the public download and an export of SVN
  `tags/0.4.0` equal to the build; the GitHub release's zip SHA-256 equal
  to the build.
- Reasoned: none. Not done, unlike 0.3.0: the update test from 0.3.0 and
  an upload through `media-new.php` in Chrome.
- Decided by Maurice: the push, the SVN commit, the tag and the GitHub
  release.

## 2026-10-07 — 0.4.0 tested by hand after the release

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, doe de update-test en de upload in Chrome".
- Produced: the result in `notes/wporg-submission.md` (the 0.4.0 entry).
- Measured: in the release environment, 0.3.0 from wordpress.org with a
  signed text uploaded under it (not stored, not counted); wordpress.org's
  update check polled every two minutes for 30 minutes and asked directly
  at 10:32 UTC: still 0.3.0; 0.4.0 installed over it from the public zip:
  the text counted as never checked, checked `Valid`; two texts uploaded
  through `media-new.php` in Chrome (logged in as wp-env's local test
  admin): `Valid` and `Invalid` (`assertion.dataHash.mismatch`) after
  WP-Cron ran, the column and the dashboard widget as expected.
- Reasoned: none.
- Decided by Maurice: run the two hand tests.

## 2026-10-07 — SPEC-037 (a findable name) drafted

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "meer gebruikers van de plugin"; "ik wil die naam aanpassen om
  vindbaarder te worden"; "ja, kies A en schrijf SPEC-037".
- Produced: `specs/SPEC-037-findable-name.md` (draft): the name Tracefern
  Media Check for Content Credentials (C2PA), seven criteria, four open
  questions.
- Measured: the directory API (active installs, downloads, ratings; the
  place for `c2pa`, `content credentials`, `image authenticity`, `ai image`,
  `ai label`); the first 15 results for `content credentials`; every
  tracked file that names the plugin; the readme's size with the new name
  (10,268 bytes).
- Reasoned: the trademark rule from SPEC-020; that a display name can change
  without a new review.
- Decided by Maurice: option A for the name.

## 2026-10-07 — SPEC-037 approved; its tests, red

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord met alle voorstellen".
- Produced: SPEC-037 approved with the four decisions and Traceability rows;
  `tests/Unit/NameTest.php` (the new name, AC2, AC3);
  `tests/Unit/ReadmeTest.php` (AC6); the new name in
  `tests/Integration/PrivacyTest.php` and `tests/Release/ReleaseTest.php`.
- Measured: the unit suite: 4 red (the name, AC2, AC3, AC6), 125 passed.
- Decided by Maurice: every open question as proposed (the privacy text's
  key; the readme shortened; the banner remade; version 0.4.1).

## 2026-10-07 — SPEC-037 built: Tracefern Media Check for Content Credentials (C2PA); 0.4.1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: build SPEC-037 (approved earlier).
- Produced: the new display name in every shipped file and in `NOTES.md`;
  "Tracefern reads …" in the privacy text and "Tracefern verifies …" in the
  readme, where the full name would repeat itself; the readme shortened
  (10,151 bytes with the 0.4.1 changelog line); the banner's source with the
  name on two lines and "every file you upload", both banner PNGs remade;
  version 0.4.1; SPEC-037 implemented with its Traceability.
- Measured: `composer check` (129); the privacy tests in the test
  environment (3); the banner rendered with headless Chrome at 1544×500 and
  looked at, halved to 772×250.
- Decided by Maurice: none beyond SPEC-037's decisions.

## 2026-10-07 — Release 0.4.1

- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, push en zet release 0.4.1 klaar"; "svn commit is gedaan";
  "ja, maak de tag en de GitHub-release".
- Produced: the build of `38ed6e2` kept in `build/submitted/`; a fresh SVN
  working copy (trunk from the build, `tags/0.4.1`, the two banners in
  `assets/`), committed by Maurice as r3732510; annotated tag `v0.4.1` on
  `38ed6e2`; GitHub release 0.4.1 with the zip; the record in
  `notes/wporg-submission.md` §5.
- Measured: CI run 37615267783 (9 jobs green); the update from 0.4.0 by hand
  (SPEC-037 AC5); `diff -r` of the build against `trunk/` and `tags/0.4.1`
  empty; the plugin API and page on 0.4.1 with the new name; the public
  download and SVN `tags/0.4.1` equal to the build; the release's zip
  SHA-256 equal to the build; the search places (unchanged so far).
- Decided by Maurice: the push, the SVN commit, the tag and the GitHub
  release.

## 2026-10-08 — The bundled verifier to v0.5.1 (SPEC-006 amendment 14)
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, begin met de plugin, SPEC-038 eerst opzij", then
  "akkoord, amendement 14 bevestigd".
- Produced: the unpushed SPEC-038 draft commit moved to branch
  `spec-038-draft`, `main` reset to `origin/main`; `composer.json`
  `^0.5.1` and the lock on v0.5.1; SPEC-006 amendment 14;
  `MaintenanceCheckTest` on `v0.5.1`; a sentence in `NOTES.md`.
- Measured: the validity of all 53 bundled anchors today (none outside;
  earliest expiry 2030-05-08) and their newest `notBefore` dates; the
  verifier's 601 fixture files under the plugin's bundled settings,
  DigiCert on and off, with v0.5.0 (a worktree) and v0.5.1: identical,
  1,202 runs; the WPCS sniffs on v0.5.0's and v0.5.1's `src/` without
  `src/Cli`: equal counts; `MaintenanceCheckTest` red on the old pin,
  then `composer check` (129 passed).
- Decided by Maurice: SPEC-038 aside, and amendment 14.

## 2026-10-08 — Release commit 0.4.2
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, bereid de release-commit 0.4.2 voor".
- Produced: `Version: 0.4.2` in the plugin header, `Stable tag: 0.4.2`
  and the changelog entry in `readme.txt` (replacing 0.4.1's, as the
  readme sits near its size limit; earlier versions are linked).
- Measured: `composer check`, first red on SPEC-037 AC6 (the readme at
  10,222 bytes, over the 10,180 limit), then 129 passed with a shorter
  line (10,169 bytes); the release suite on this commit (below).
- Decided by Maurice: none yet; push, SVN, tag and GitHub release wait.

## 2026-10-08 — Release 0.4.2
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en zet de SVN-werkkopie klaar"; "svn commit is
  gedaan"; "akkoord, maak de tag en de GitHub-release na groene CI".
- Produced: push of `9072fa9` and `c16a4f7`; the build kept in
  `build/submitted/`; a fresh SVN working copy `build/svn-0.4.2` (trunk
  from the build, `tags/0.4.2`), committed by Maurice as r3735411;
  annotated tag `v0.4.2` on `c16a4f7`; GitHub release 0.4.2 with the zip;
  the record in `notes/wporg-submission.md` §5.
- Measured: CI run 37831301072 (9 jobs green, finished after the SVN
  commit); `diff -r` of the build against `trunk/` and `tags/0.4.2`; the
  plugin API on 0.4.2; the public download and SVN `tags/0.4.2` equal to
  the build; the release's zip SHA-256 equal to the build.
- Decided by Maurice: the push, the SVN commit, the tag and the GitHub
  release.

## 2026-10-08 — The bundled verifier to v0.5.2 (SPEC-006 amendment 15)
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push 81ecdb9 en zet de plugin op 0.5.2", then
  "akkoord, amendement 15 bevestigd".
- Produced: `composer.json` `^0.5.2` and the lock on v0.5.2; SPEC-006
  amendment 15; `MaintenanceCheckTest` on `v0.5.2`; a sentence in
  `NOTES.md`.
- Measured: the WPCS sniffs on v0.5.2's `src/` without `src/Cli` (the
  baseline's counts); the verifier's 604 fixture files under the plugin's
  bundled settings, DigiCert on and off, with v0.5.1 (a worktree) and
  v0.5.2: identical, 1,208 runs; `MaintenanceCheckTest` red on the old
  pin, then `composer check`.
- Decided by Maurice: amendment 15.

## 2026-10-08 — Release commit 0.4.3
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push 81ecdb9 en zet de plugin op 0.5.2" (the release
  that carries it).
- Produced: `Version: 0.4.3`, `Stable tag: 0.4.3` and the changelog entry
  in `readme.txt`, replacing 0.4.2's.
- Measured: `composer check`; the readme's size; the integration,
  multisite and release suites (below, in the record of the release).
- Decided by Maurice: none yet; push, SVN, tag and GitHub release wait.

## 2026-10-08 — Release 0.4.3
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en zet de SVN-werkkopie klaar"; "svn commit is
  gedaan"; "akkoord, maak de tag en de GitHub-release na groene CI".
- Produced: push of `824b38e` and `0e1a672`; the build kept in
  `build/submitted/`; a fresh SVN working copy `build/svn-0.4.3`
  (trunk from the build, `tags/0.4.3`), committed by Maurice as
  r3735479; annotated tag `v0.4.3` on `0e1a672`; GitHub release 0.4.3
  with the zip; the record in `notes/wporg-submission.md` §5.
- Measured: the Release (17), integration (287) and multisite (9) suites
  before the push; CI run 37840036165 (9 jobs green, finished after the
  SVN commit); `diff -r` of the build against `trunk/` and `tags/0.4.3`;
  the plugin API on 0.4.3; the public download and SVN `tags/0.4.3`
  equal to the build; the release's zip SHA-256 equal to the build.
- Decided by Maurice: the push, the SVN commit, the tag and the GitHub
  release.

## 2026-10-09 — The bundled verifier to v0.5.3 (SPEC-006 amendment 16)
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "push en begin met de WordPress-plugin 0.4.4", then "akkoord,
  amendement 16 bevestigd".
- Produced: `composer.json` `^0.5.3` and the lock on v0.5.3; SPEC-006
  amendment 16; `MaintenanceCheckTest` on `v0.5.3`; the WPCS baseline at
  745 `ExceptionNotEscaped` for v0.5.3; a sentence in `NOTES.md`.
- Measured: the verifier's 483 JPEG, PNG and WebP fixtures under the
  plugin's bundled settings, DigiCert on and off, with v0.5.2 and v0.5.3
  (966 runs each; 36 moved, all synthetic probes, `Valid` to `Invalid`);
  the WPCS sniffs on v0.5.2's and v0.5.3's `src/` without `src/Cli`, per
  file (one more in `Jumbf/JumbfParser.php`); `MaintenanceCheckTest` red on
  the old pin, then `composer check` (129 passed).
- Decided by Maurice: amendment 16, and the baseline of 745 after review.

## 2026-10-09 — Release commit 0.4.4
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "push en begin met de WordPress-plugin 0.4.4" (the release that
  carries verifier 0.5.3).
- Produced: `Version: 0.4.4`, `Stable tag: 0.4.4` and the changelog entry
  in `readme.txt`, replacing 0.4.3's.
- Measured: `composer check`; the integration, multisite and release
  suites (in the record of the release).
- Decided by Maurice: none yet; push, SVN, tag and GitHub release wait.

## 2026-10-09 — Release 0.4.4
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en zet de SVN-werkkopie klaar"; "svn commit is
  gedaan"; "akkoord, maak de tag en de GitHub-release".
- Produced: push of `d1175ad` and `0c030b8`; the build kept in
  `build/submitted/`; a fresh SVN working copy `build/svn-0.4.4` (trunk
  from the build, `tags/0.4.4`), committed by Maurice as r3736219;
  annotated tag `v0.4.4` on `0c030b8`; GitHub release 0.4.4 with the zip;
  the record in `notes/wporg-submission.md` §5.
- Measured: the Release (17), integration (287) and multisite (9) suites
  before the push; CI run 37902821668 (9 jobs green, before the SVN
  commit); `diff -r` of the build against `trunk/` and `tags/0.4.4`; the
  plugin API on 0.4.4; the public download and SVN `tags/0.4.4` equal to
  the build; the release's zip SHA-256 equal to the build.
- Decided by Maurice: the push, the SVN commit, the tag and the GitHub
  release.

## 2026-10-09 — Bundle c2pa-verifier v0.6.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, begin met de WordPress-plugin"; "akkoord, begin met
  stap 1"; "akkoord, amendement 1 goedgekeurd, maak stap 1 af".
- Produced: `composer.json` `^0.6` and the lock on v0.6.0;
  `MaintenanceCheckTest` reads `v0.6.0`; `tests/wpcs-verifier-baseline.json`
  at 754 `ExceptionNotEscaped`; SPEC-006 amendment 17; SPEC-036 amendment
  1 and `TextTest` AC4 on `manifest.text.multipleWrappers`; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.5.3`, green after the
  update; the release suite red on the baseline (754 against 745) and the
  integration suite red on `TextTest` AC4 (`general.error`), both before
  the change; phpcs with the plugin's sniffs on v0.5.3's and v0.6.0's
  `src/` without `src/Cli` (745 and 754, the nine new lines read one by
  one); the verifier's 547 JPEG, PNG and WebP fixtures under the bundled
  settings with and without DigiCert, under 0.5.3 and 0.6.0 (1094 runs:
  22 synthetic probes move state, no real file moves); `composer check`;
  the release, integration and multisite suites after the change.
- Reasoned: a manifest label in an exception message cannot reach output,
  since the plugin stores status codes and never shows a verifier message.
- Decided by Maurice: SPEC-006 amendment 17 and SPEC-036 amendment 1.

## 2026-10-09 — Release 0.5.0 prepared
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, begin met stap 2" (the release that carries verifier
  0.6.0).
- Produced: `Version: 0.5.0`, `Stable tag: 0.5.0` and the changelog entry
  in `readme.txt`, replacing 0.4.4's.
- Measured: `composer check`; `readme.txt` under 10,180 bytes; the
  integration, multisite and release suites (in the record of the
  release).
- Decided by Maurice: none yet; push, SVN, tag and GitHub release wait.

## 2026-10-09 — Release 0.5.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en zet de SVN-werkkopie klaar"; "svn commit is
  gedaan"; "akkoord, maak de tag en de GitHub-release".
- Produced: push of `aec36bc` and `3dfacd1`; the build kept in
  `build/submitted/`; a fresh SVN working copy `build/svn-0.5.0` (trunk
  from the build, `tags/0.5.0`), committed by Maurice as r3737056;
  annotated tag `v0.5.0` on `3dfacd1`; GitHub release 0.5.0 with the zip;
  the record in `notes/wporg-submission.md` §5.
- Measured: the Release (17), integration (287) and multisite (9) suites
  before the push; CI run 37955478495 (9 jobs green, before the SVN
  commit); `diff -r` of the build against `trunk/` and `tags/0.5.0`; the
  plugin API on 0.5.0; the public download and SVN `tags/0.5.0` equal to
  the build; the release's zip SHA-256 equal to the build.
- Decided by Maurice: the push, the SVN commit, the tag and the GitHub
  release.

## 2026-10-13 — Bundle c2pa-verifier v0.6.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, pak het op als 0.5.1"; "ja, amendement 18 goedgekeurd".
- Produced: the lock on v0.6.1; `MaintenanceCheckTest` reads `v0.6.1`;
  SPEC-006 amendment 18; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.6.0`, green after
  `composer update provemark/c2pa-verifier`; the verifier's 552 JPEG, PNG
  and WebP fixtures under the bundled settings with and without DigiCert,
  under 0.6.0 and 0.6.1 (1,104 runs, 0 exceptions: only the five
  `databox/` files differ, and only `c2pasign-logo.png` moves state,
  `Invalid` to `Valid`); `composer check` (129 passed), integration (287),
  multisite (9) and release (17, baseline unchanged) suites.
- Decided by Maurice: release as 0.5.1; SPEC-006 amendment 18.

## 2026-10-13 — Release 0.5.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, pak het op als 0.5.1".
- Produced: header `Version: 0.5.1`, `Stable tag: 0.5.1`, the changelog
  entry for 0.5.1 replacing 0.5.0's (readme.txt 10,171 bytes).
- Measured: the suites on this commit, recorded in
  `notes/wporg-submission.md` §5 with the zip's SHA-256.
- Decided by Maurice: release as 0.5.1, bundling c2pa-verifier 0.6.1.

## 2026-10-13 — Record the 0.5.1 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, push het maar"; "svn commit is gedaan"; "ja, doe het maar".
- Produced: the 0.5.1 entry in `notes/wporg-submission.md` §5; tag
  `v0.5.1` and the GitHub release with the submitted zip.
- Measured: CI run 38354438297 green (9 jobs) before the SVN commit;
  r3743011; the plugin API at 0.5.1; the public download and an export of
  `tags/0.5.1` equal to the build; the release asset's SHA-256 after
  download. The release notes' first wording ("now verifies") was
  corrected to the plugin's own label, "Intact: signer not trusted".
- Decided by Maurice: the push, the SVN commit (his), the tag and release.

## 2026-10-13 — Bundle c2pa-verifier v0.7.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, begin met de plugin"; "akkoord, amendement 19 approved,
  plugin 0.6.0".
- Produced: `composer.json` at `^0.7` and the lock on v0.7.0;
  `MaintenanceCheckTest` reads `v0.7.0`; SPEC-006 amendment 19; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.6.1`, green after
  `composer update provemark/c2pa-verifier`; the plugin's `Outcome` over
  the verifier's 563 JPEG, PNG and WebP fixtures under the bundled settings
  with and without DigiCert, under 0.6.1 and 0.7.0 (1,126 runs, 0
  exceptions: only the eight `exclusion-coverage/` attack files move state,
  `Valid` to `Invalid`, and two `binding/` files change codes); `composer
  check` (129 passed), integration (287) and multisite (9) suites; the
  release suite (17) after raising AC4's WPCS baseline by fifteen reviewed
  `ExceptionNotEscaped` (754 to 769: the new JPEG segment walk, `seek()`,
  and one BMFF message; the plugin never shows a verifier message).
- Decided by Maurice: SPEC-006 amendment 19; release as 0.6.0.

## 2026-10-13 — Release 0.6.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, amendement 19 approved, plugin 0.6.0".
- Produced: version 0.6.0 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.7.0).
- Measured: `composer check`, and the release suite on the release commit
  (below, before any push).
- Decided by Maurice: release as 0.6.0.

## 2026-10-13 — Record the 0.6.0 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push, tag en commit naar WordPress.org"; "svn commit is
  gedaan".
- Produced: the 0.6.0 entry in `notes/wporg-submission.md` §5; the SVN
  working copy prepared (trunk replaced, `tags/0.6.0` copied); tag
  `v0.6.0` and the GitHub release with the submitted zip.
- Measured: CI run 38410707128 green (9 jobs) before the SVN commit;
  r3744205; the plugin API at 0.6.0; the public download and an export of
  `tags/0.6.0` equal to the build; the plugin page 200; the release asset's
  SHA-256 after download.
- Decided by Maurice: the push, the SVN commit (his), the tag and release.

## 2026-10-21 — Bundle the C2PA trust lists of 2026-10-17
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "moet deze nog een update of is er iets gewijzigd upstream?";
  "akkoord, en sluit #2 maar".
- Produced: `trust/C2PA-TRUST-LIST.pem` and `C2PA-TSA-TRUST-LIST.pem`
  from `c2pa-org/conformance-public` `47009ee`, unchanged;
  `TrustConfig::LIST_DATE` and `LIST_COMMIT`; `trust/README.md`; the tests
  that name the list (`TrustConfigTest`, `TrustTest`,
  `MaintenanceCheckTest`); SPEC-004 amendment 2. Issue #2 closed as
  superseded (v0.7.0 is bundled).
- Measured: the certificate subjects of old and new lists (three NETLOCK
  certificates added, none removed); the unit tests red on the new date
  and commit (3 failed), then green (129) after the change, AC9's stale
  boundary moved to 2027-04-18 along the way (it was red too, missed in
  the first pass); the SPEC-004 integration group (15); the verifier's
  563 JPEG, PNG and WebP fixtures under old and new lists, DigiCert on and
  off (2,252 runs, 0 exceptions, 0 state moves); unit (129) and
  integration (287) suites green. A first integration run had 8 failures
  in `VerdictTest` while a second run overlapped it on the same wp-env;
  `VerdictTest` alone (7) and a clean full run were green, so the overlap
  is the likely cause (reasoned).
- Reasoned: only a file signed under NETLOCK can move, `Valid` to
  `Trusted`; earlier entries keep their recorded source.
- Decided by Maurice: the update; closing #2; SPEC-004 amendment 2.

## 2026-10-21 — Release 0.6.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "amendement 2 approved, ga door met 0.6.1".
- Produced: version 0.6.1 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles the C2PA trust lists of 2026-10-17).
- Measured: the first changelog wording put `readme.txt` 38 bytes over
  SPEC-037 AC6's budget (red), shortened to 10,149 bytes; `composer
  check` (129 passed); the release suite (17) on the built zip.
- Decided by Maurice: release as 0.6.1.

## 2026-10-21 — Record the 0.6.1 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push, tag en commit naar WordPress.org"; "svn commit is
  gedaan".
- Produced: the 0.6.1 entry in `notes/wporg-submission.md` §5; the SVN
  working copy prepared (trunk replaced, `tags/0.6.1` copied); tag
  `v0.6.1` and the GitHub release with the submitted zip.
- Measured: the multisite suite (9); the zip the earlier Release run
  tested still said 0.6.0 (built before the release commit), so the
  release entry above overstated it; rebuilt on `5eb2f8c` and the Release
  suite rerun (17). CI run 39564975308 green (9 jobs) before the SVN
  commit; r3757915; the plugin API at 0.6.1; the public download and an
  export of `tags/0.6.1` equal to the build; the plugin page 200; the
  release asset's SHA-256 after download.
- Decided by Maurice: the push, the SVN commit (his), the tag and release.

## 2026-10-22 — Bundle c2pa-verifier v0.7.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "kan je er ook voor zorgen dat het overal wordt doorgevoerd in elke
  repo waar de verifier wordt gebruikt"; "akkoord"; "akkoord, amendement 20
  goedgekeurd, plugin 0.6.2".
- Produced: the lock on v0.7.1 (`composer.json` keeps `^0.7`);
  `MaintenanceCheckTest` reads `v0.7.1`; the `verifier` field of
  `tests/wpcs-verifier-baseline.json`; SPEC-006 amendment 20; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.7.0`, green after
  `composer update provemark/c2pa-verifier`; the plugin's `Outcome` over the
  verifier's 566 JPEG, PNG and WebP fixtures under the bundled settings with
  and without DigiCert, under 0.7.0 and 0.7.1 (1,132 runs, 0 exceptions:
  only the two crafted `acknowledged-kind/` files move state, `Valid` to
  `Invalid`); `composer check` (129 passed), integration (287), multisite
  (9) and release (17) suites, the last with the baseline counts unchanged.
- Decided by Maurice: SPEC-006 amendment 20; release as 0.6.2.

## 2026-10-22 — Release 0.6.2
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, amendement 20 goedgekeurd, plugin 0.6.2".
- Produced: version 0.6.2 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.7.1).
- Measured: `composer check` (129 passed; the first changelog line was 16
  bytes over SPEC-037 AC6's room and was shortened), and the release suite
  (17 passed) on the release commit, before any push.
- Decided by Maurice: release as 0.6.2.

## 2026-10-22 — Record the 0.6.2 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ik heb de svn gedaan, dan kan 2 ook".
- Produced: the zip in `build/submitted/`; a fresh SVN working copy with
  `trunk/` replaced and `tags/0.6.2` copied (committed by Maurice as
  r3760512); git tag `v0.6.2` on `7c75f45` and a GitHub release with the
  zip; the 0.6.2 entry in `notes/wporg-submission.md`.
- Measured: the Release suite on the `7c75f45` build (12 passed, the five
  Playground tests blocked by a bot challenge on `playground.wordpress.net`
  here; 17 green in CI run 39841930510); the plugin API reports 0.6.2; the
  public download and an export of SVN `tags/0.6.2` equal the build; the
  plugin page answers 200; the release zip's SHA-256 after download.
- Decided by Maurice: the SVN commit (his own), then the tag and release.

## 2026-10-23 — Bundle c2pa-verifier v0.8.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "zet eerst op de demo. De drupal module gaat pas op alpha2 en
  wordpress kan nu al"; "ja goed" (the baseline and plugin 0.7.0).
- Produced: `composer.json` on `^0.8` and the lock on v0.8.0;
  `MaintenanceCheckTest` reads `v0.8.0`; `tests/wpcs-verifier-baseline.json`
  (verifier field, counts and the review of each new finding); SPEC-006
  amendment 21; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.7.1`, green after; the
  plugin's `Outcome` over the verifier's 572 JPEG, PNG and WebP fixtures
  under the bundled settings with and without DigiCert, under 0.7.1 and
  0.8.0 (1,144 runs, 0 exceptions, no entry moves in any field); WPCS on
  the shipped `src/` of both versions, finding by finding;
  `composer check` (129 passed), integration (287), multisite (9),
  release: `ReleaseTest` 11 of 11 with the new baseline, `PreviewTest`
  green on the first run of this build and then blocked by
  playground.wordpress.net answering 403 for `wp-cli.phar` (outside the
  plugin).
- Decided by Maurice: bundle 0.8.0; the baseline as reviewed; release as
  0.7.0.

## 2026-10-23 — Release 0.7.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja goed" (plugin 0.7.0).
- Produced: version 0.7.0 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.8.0).
- Measured: on the release commit, before any push: `composer check`
  (129 passed), `ReleaseTest` (11 passed) and `PreviewTest` (6 passed,
  once playground.wordpress.net answered again): the release suite 17 of 17.

## 2026-10-23 — Record the 0.7.0 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja publiceren"; "ik heb de svn gedaan".
- Produced: the push of `main`; the zip in `build/submitted/`; a fresh SVN
  working copy with `trunk/` replaced and `tags/0.7.0` copied (committed
  by Maurice as r3762121); git tag `v0.7.0` on `f489a5f` and a GitHub
  release with the zip; the 0.7.0 entry in `notes/wporg-submission.md`.
- Measured: CI run 39991992440 (9 of 9); the plugin API reports 0.7.0;
  the public download and an export of SVN `tags/0.7.0` equal the build;
  the plugin page answers 200; the release zip's SHA-256 after download.
- Decided by Maurice: publish; the SVN commit (his own).

## 2026-10-24 — Bundle c2pa-verifier v0.8.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "doe nu de WordPress-plugin"; "akkoord, bouw stap 1 en 2" (bundle
  0.8.1, then release 0.7.1).
- Produced: the lock on v0.8.1 (`composer.json` stays `^0.8`);
  `MaintenanceCheckTest` reads `v0.8.1`; `tests/wpcs-verifier-baseline.json`
  (verifier field and review note); SPEC-006 amendment 22; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.8.0`, green after; the
  plugin's `Outcome` over the verifier's 581 JPEG, PNG and WebP fixtures
  under the bundled settings with and without DigiCert, under 0.8.0 and
  0.8.1 (1,162 runs, 0 exceptions): only the five graph-fuzz fault files
  move, `Valid` to `Invalid`, in both modes; WPCS on the verifier's `src/`
  of both versions: the same counts.
- Decided by Maurice: bundle 0.8.1; release as 0.7.1.

## 2026-10-24 — Release 0.7.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, bouw stap 1 en 2" (plugin 0.7.1).
- Produced: version 0.7.1 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.8.1). The first changelog line
  was seven bytes over SPEC-037 AC6's room and was shortened.
- Measured: on the release commit, before any push: `composer check`
  (129 passed) and the release suite (17 of 17, `PreviewTest` included),
  on a build whose zip carries 0.7.1 and verifier 0.8.1.

## 2026-10-24 — Record the 0.7.1 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push en tag v0.7.1 en maak de GitHub-release";
  "akkoord, zet de SVN-werkkopie klaar"; "ik heb de svn gedaan".
- Produced: the push of `main`; the zip in `build/submitted/`; git tag
  `v0.7.1` on `432aecd` and a GitHub release with the zip; a fresh SVN
  working copy with `trunk/` replaced and `tags/0.7.1` copied (committed
  by Maurice as r3762970); the 0.7.1 entry in `notes/wporg-submission.md`.
- Measured: CI run 40079040451 (9 of 9); the release zip's SHA-256 after
  download; the plugin API reports 0.7.1; the public download and an
  export of SVN `tags/0.7.1` equal the build; the plugin page answers 200.
- Decided by Maurice: push, tag and GitHub release; the SVN commit (his
  own).

## 2026-10-25 — Bundle c2pa-verifier v0.8.2
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, stop colima en doe de plugin en demo" (bundle 0.8.2,
  then release 0.7.2).
- Produced: the lock on v0.8.2 (`composer.json` stays `^0.8`);
  `MaintenanceCheckTest` reads `v0.8.2`; `tests/wpcs-verifier-baseline.json`
  (verifier field, `ExceptionNotEscaped` 796 to 802, review note); SPEC-006
  amendment 23; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.8.1`, green after; the
  plugin's `Outcome` over the verifier's 598 JPEG, PNG and WebP fixtures
  under the bundled settings with and without DigiCert, under 0.8.1 and
  0.8.2 (1,196 runs, 0 exceptions): only six files new in the verifier
  move (12 runs); WPCS on the verifier's `src/` of both versions: six more
  `ExceptionNotEscaped`, all in `Cose/SignatureVerifier.php`'s new
  message; `composer check` (129 passed); the integration suite (287
  passed) and the multisite suite (9 passed).
- Decided by Maurice: bundle 0.8.2. The baseline's six new findings are
  for him to review.

## 2026-10-25 — Release 0.7.2
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, stop colima en doe de plugin en demo" (plugin 0.7.2).
- Produced: version 0.7.2 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.8.2).
- Measured: on the release commit, before any push: `composer check`
  (129 passed), `ReadmeTest` (SPEC-037 AC6, the readme still fits) and the
  release suite (17 of 17), on a build whose zip carries 0.7.2 and
  verifier 0.8.2 (zip SHA-256 begins `abd9d4756559bfc3`).

## 2026-10-25 — Record the 0.7.2 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push, tag v0.7.2 en maak de GitHub-release", "heb je
  commando's voor de svn?", "svn commit gedaan, controleer het".
- Produced: `main` pushed; tag `v0.7.2`; the GitHub release with the zip
  built from `5ad019d`; a fresh SVN working copy (`trunk/` replaced by the
  build, `tags/0.7.2` copied) for Maurice to commit; the 0.7.2 entry in
  `notes/wporg-submission.md`.
- Measured: CI run 40184774296 (9 of 9); the release zip's SHA-256 after
  download; `diff -r` of `tags/0.7.2` with the build before the commit;
  after r3764366, the plugin API (0.7.2), the public download and an
  export of SVN `tags/0.7.2` (both equal to the build) and the plugin page
  (200).
- Decided by Maurice: push, tag and release; he committed to SVN.

## 2026-10-26 — Bundle c2pa-verifier v0.8.3
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, ga door met de WordPress-plugin" (bundle 0.8.3, then
  release 0.7.3).
- Produced: the lock on v0.8.3 (`composer.json` stays `^0.8`);
  `MaintenanceCheckTest` reads `v0.8.3`; `tests/wpcs-verifier-baseline.json`
  (verifier field, `ExceptionNotEscaped` 802 to 810, review note); SPEC-006
  amendment 24; NOTES.
- Measured: `MaintenanceCheckTest` red on `v0.8.2`, green after; the
  plugin's `Outcome` over the verifier's 623 JPEG, PNG and WebP fixtures
  under the bundled settings with and without DigiCert, under 0.8.2 and
  0.8.3 (1,246 runs, 0 exceptions): only four files new in the verifier
  move (8 runs), `Valid` to `Invalid`; WPCS on the verifier's `src/` of both
  versions: nine new `ExceptionNotEscaped` in the ISOBMFF extractor, one
  fewer in `BmffHashCheck`; `composer check` (129 passed); the integration
  suite (287 passed, run alone; two earlier runs overlapped on the same
  site and failed only where they overlapped) and the multisite suite (9
  passed).
- Decided by Maurice: bundle 0.8.3. The baseline's eight new findings are
  for him to review.

## 2026-10-26 — Release 0.7.3
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, ga door met de WordPress-plugin" (plugin 0.7.3).
- Produced: version 0.7.3 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.8.3).
- Measured: on the release commit, before any push: `ReadmeTest` (SPEC-037
  AC6, the readme still fits; 21 passed) and the release suite (17 of 17),
  on a build whose zip carries 0.7.3 and verifier 0.8.3. The suite ran on
  the commit before this log entry was added to it; `AI-LOG.md` does not
  ship, and the zip was built again from this commit.

## 2026-10-26 — Record the 0.7.3 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push, tag en publiceer 0.7.3", "svn commit gedaan,
  controleer het".
- Produced: `main` pushed; tag `v0.7.3`; the GitHub release with the zip
  built from `d2f2abc`; a fresh SVN working copy (`trunk/` replaced by the
  build, `tags/0.7.3` copied) for Maurice to commit; the 0.7.3 entry in
  `notes/wporg-submission.md`.
- Measured: CI run 40286947917 (9 of 9); the release zip's SHA-256 after
  download; `diff -r` of `tags/0.7.3` with the build before the commit;
  after r3765776, the plugin API (0.7.3), the public download and an
  export of SVN `tags/0.7.3` (both equal to the build) and the plugin page
  (200).
- Decided by Maurice: push, tag, publish and the WPCS baseline; he
  committed to SVN.


## 2026-10-28 — The weekly check compares the trust lists, not only the commit
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "Heb je een suggestie wat hier nog moet gebeuren", "akkoord,
  begin met punt 1" (the new upstream trust lists), "akkoord, optie A",
  "akkoord, amendement goedgekeurd, schrijf de tests".
- Produced: SPEC-030 amendment 1; `tools/maintenance-check.php` fetches
  the two PEM lists at a new upstream commit and reports the trust lists
  only when one differs from `trust/`; tests for AC3, AC3a and AC6.
- Measured: upstream commit `d6dec63` (2026-10-26) leaves both PEM lists
  byte for byte equal to the bundled `47009ee`; its JSON lists hold the
  same entities, services and certificates in another order, with only
  the sequence number, issue date and next update changed. The new tests
  red first (6 of 21), green after; `composer check` (134 passed); the
  script against the real sources reports only verifier v0.9.0; on a
  copy with a changed TSA list it names that file; with a list removed it
  exits 1 without a report.
- Reasoned: no verdict can move, since the bundled files are unchanged;
  comparing bytes can still report a list upstream only reformats, which
  errs towards a report.
- Decided by Maurice: option A (compare contents) and the amendment; no
  trust-list update and no release.

## 2026-11-10 — Bundle c2pa-verifier v0.10.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "Kan je deze module updaten naar de nieuwste verifier?", then
  "akkoord, bouw stap 1 en 2", "… stap 3", "… stap 4", "akkoord, bouw
  stap 5 en keur de 8 goed".
- Produced: SPEC-006 amendment 25; `composer.json` on `^0.10` and the lock
  on v0.10.0 (from v0.8.3, over v0.9.0); `MaintenanceCheckTest` reads
  `v0.10.0`; `tests/wpcs-verifier-baseline.json` (verifier field,
  `base64_encode` 8 to 12, `json_encode` 4 to 6, `ExceptionNotEscaped` 810
  to 836, review notes).
- Measured: `MaintenanceCheckTest` red on `v0.8.3`, green after; the
  plugin's `Outcome` over the verifier's 668 JPEG, PNG and WebP fixtures
  under the bundled settings with and without DigiCert, under 0.8.3 and
  0.10.0 (1,336 runs, 0 exceptions escaping `Checker`): 14 files move,
  alike in both modes (28 runs): six `numeric-label/` files from `error`
  to a verdict, three CAWG files `Valid` to `Invalid`, five
  `assertion-cbor-*` files keep `Invalid` with `assertion.cbor.invalid`
  for `general.error`; no `Trusted` moves; `error` runs 22 to 10. WPCS on
  the verifier's `src/` of both versions (0.8.3 equal to the old
  baseline); `composer check` (134 passed); the integration
  suite (287 passed) and the multisite suite (9 passed), run one after
  the other; the release suite with AC4 on the build of this commit
  follows it, as the build packs HEAD.
- Reasoned: no plugin code changes, as the plugin calls none of the new
  API and tests for no status code; the sodium_compat fix and the JPEG
  segment and PNG chunk limits are not in the fixture corpus and rest on
  the verifier's CHANGELOG.
- Decided by Maurice: bundle 0.10.0 in one step; the amendment; the new
  baseline and the eight findings of 0.8.3 left for his review.

## 2026-11-10 — Release 0.8.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, bereid de release-commit voor 0.8.0 voor".
- Produced: version 0.8.0 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.10.0, with the fixes of its
  security review; a longer line went over SPEC-037 AC6's byte cap and was
  shortened).
- Measured: on the release commit, before any push: `ReadmeTest` (SPEC-037
  AC6, 10,134 bytes; 21 passed) and the release suite (17 of 17), on a
  build whose zip carries 0.8.0 and verifier v0.10.0. The suite ran on the
  commit before this log entry was added to it; `AI-LOG.md` does not ship,
  and the zip was built again from this commit.

## 2026-11-10 — Record the 0.8.0 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "akkoord, push maar", "gecommit, controleer de release",
  "akkoord, tag en release maar".
- Produced: the push of `a6d9ab3` and `6b74900`; a sparse SVN working copy
  with `trunk/` replaced by the build and `tags/0.8.0` copied; tag `v0.8.0`
  and the GitHub release with the zip; the 0.8.0 entry in
  `notes/wporg-submission.md` §5.
- Measured: CI run 42786236874 (9 of 9); `diff -r` of `trunk/` with the
  build before the commit; after r3794221, the plugin API (0.8.0), the
  public download and an export of SVN `tags/0.8.0` (both equal to the
  build; the directory repacks the zip, so its SHA-256 differs) and the
  plugin page (200); the GitHub release's zip SHA-256 after download,
  equal to the build.
- Decided by Maurice: push, tag and release; he committed to SVN.

## 2026-11-11 — Bundle the C2PA trust lists of 2026-11-04
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "sluit #4 en werk de trust lists bij in tracefern".
- Produced: `trust/C2PA-TRUST-LIST.pem` and `C2PA-TSA-TRUST-LIST.pem`
  from `c2pa-org/conformance-public` `a95f2c4`, unchanged;
  `TrustConfig::LIST_DATE` and `LIST_COMMIT`; `trust/README.md`; the tests
  that name the list (`TrustConfigTest`, `TrustTest`,
  `MaintenanceCheckTest`); SPEC-004 amendment 3. Issue #4 closed (v0.10.0
  is bundled since 0.8.0).
- Measured: the certificate subjects and SHA-256 fingerprints of old and
  new lists (one certificate added to both, *Samsung C2PA Root CA G1*;
  none removed; nothing else in the files changed); the unit tests red on
  the new date, commit and stale boundary (4 failed), then green (134);
  the verifier's 677 JPEG, PNG and WebP fixtures under old and new lists,
  DigiCert on and off (2,708 runs, 0 exceptions, 0 state moves), and the
  same probe against a signer list cut to one certificate (4 moves), so
  the probe sees a change. Last week's red CI run 42806432173 was a failed
  download of a fixture from raw.githubusercontent.com in the release
  build (the URL answers 200 now); its failed jobs were run again.
- Reasoned: only a file whose signer or time-stamp chains to the Samsung
  root can move; earlier entries keep their recorded source.
- Decided by Maurice: the update; closing #4.

## 2026-11-11 — Bundle c2pa-verifier v0.10.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "push maar en bereid tracefern 0.8.1 voor".
- Produced: `composer.lock` (v0.10.0 → v0.10.1, `composer.json` unchanged at `^0.10`); `MaintenanceCheckTest` reads `v0.10.1`; SPEC-006 amendment 26.
- Measured: the plugin's `Outcome` over the verifier's 677 JPEG, PNG and WebP fixtures, DigiCert on and off, under both versions (1,354 runs, 0 exceptions): 5 files move alike in both modes, all `Valid` to `Invalid` with `hashedURI.missing` (`icons/agents-icon.png` and four `icon-forms/` probes); no `Trusted` verdict moves; `error` runs stay 10. The verifier's own note names one file because it measured at 2026-10-27, before the probes' certificates (checked: all eight probes `Invalid` under both versions at that time). `MaintenanceCheckTest` red on the old lock, green after (a first edit also changed AC4's fixed tag list and turned it red; reverted). Unit (134), integration (287), multisite (9), release suite (17, nothing beyond the WPCS baseline) green.
- Reasoned: no plugin code changes; the plugin has no `match` over `StatusCode`.
- Decided by Maurice: the update (a patch, 0.10.1).

## 2026-11-11 — Release 0.8.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "bereid tracefern 0.8.1 voor".
- Produced: version 0.8.1 in the plugin header and `readme.txt` (Stable tag, changelog: bundles c2pa-verifier 0.10.1 and the C2PA trust lists of 2026-11-04).
- Measured: `readme.txt` 10,134 bytes (under ReadmeTest's 10,240); a first build from the commit before the header change carried `Version: 0.8.0` (the build reads the commit, not the working tree), so the release suite runs on a build of this commit.
- Decided by Maurice: release 0.8.1 prepared; push, SVN, tag and GitHub release wait for his word.

## 2026-11-11 — Record the 0.8.1 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "push maar"; "zet de SVN working copy klaar"; "svn commit is gedaan"; "tag en release v0.8.1 maar".
- Produced: the push of `7b807e0` and `af14591`; a sparse SVN working copy with `trunk/` replaced by the build and `tags/0.8.1` copied; tag `v0.8.1` and the GitHub release with the zip; the 0.8.1 entry in `notes/wporg-submission.md` §5.
- Measured: CI run 43023049606 (9 of 9); `diff -r` of `trunk/` and `tags/0.8.1` with the build before the commit; after r3796376, the plugin API (0.8.1), the public download and an export of SVN `tags/0.8.1` (both equal to the build) and the plugin page (200); the GitHub release's zip SHA-256 after download, equal to the build.
- Decided by Maurice: push, tag and release; he committed to SVN.

## 2026-11-13 — Bundle c2pa-verifier v0.11.0
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "werk Tracefern bij naar verifier 0.11.0".
- Produced:
  - `composer.json` on `^0.11` and the lock on v0.11.0 (from v0.10.1);
  - `MaintenanceCheckTest` reads `v0.11.0`;
  - SPEC-006 amendment 27;
  - `tests/wpcs-verifier-baseline.json`: `verifier` v0.11.0,
    `ExceptionNotEscaped` 836 to 846, the `about` text;
- Measured:
  - `MaintenanceCheckTest` red on the v0.10.1 lock, green after.
  - The plugin's `Checker` and `Outcome` over the verifier's 700 JPEG,
    PNG and WebP fixtures (at `7e325eb`), DigiCert on and off, under both
    versions: 1,400 runs, 0 exceptions. Each side loaded its own vendor
    tree.
    - 23 files move alike in both modes, all of them the verifier's
      probes. Six go `Invalid` to `Valid`: five `box-hash/written*` and
      `slashless/all-slashless.png`. The rest stay `Invalid` with codes
      that now name the cause; the Bing file now reports its expired leaf.
    - No `Trusted` verdict moves; `error` runs stay 10.
  - WPCS on both versions' `src/` (without `src/Cli`): +10
    `ExceptionNotEscaped`, all in `Hash/JpegBoxMap.php` (integers, hex
    bytes, names from its own table).
  - `composer check` (134 passed), integration (287) and multisite (9)
    green.
  - The release suite followed the commit, on a build of `463e2a6`: 17
    passed, AC4 within the new baseline.
- Reasoned: no plugin code changes; the plugin has no `match` over
  `StatusCode` and calls none of the new API.
- Decided by Maurice: the update; amendment 27 and the ten new findings
  ("goedgekeurd, commit en draai de release-suite").

## 2026-11-13 — Release 0.8.2
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "bereid tracefern 0.8.2 voor".
- Produced: version 0.8.2 in the plugin header and `readme.txt` (Stable tag, changelog: bundles c2pa-verifier 0.11.0, which verifies the box hash that Microsoft Bing Image Creator writes in JPEGs); the 463e2a6 entry no longer says the release suite was not run.
- Measured: `readme.txt` 10,174 bytes (under ReadmeTest's 10,240; ReadmeTest 21 passed); the release suite on a build of this commit (the build reads the commit, not the working tree).
- Decided by Maurice: release 0.8.2 prepared; push, SVN, tag and GitHub release wait for his word.

## 2026-11-13 — Record the 0.8.2 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "push"; "bereid de svn-release van tracefern 0.8.2 voor"; "svn commit is gedaan"; "tag en release v0.8.2 maar"; "leg de 0.8.2-release vast".
- Produced: the push of `fc6958c`; a sparse SVN working copy with `trunk/` replaced by the build and `tags/0.8.2` copied; tag `v0.8.2` and the GitHub release with the zip; the 0.8.2 entry in `notes/wporg-submission.md` §5.
- Measured: CI run 43406697314 (9 of 9); `diff -r` of `trunk/` and `tags/0.8.2` with the build before the commit; after r3800187, the plugin API (0.8.2), the public download and an export of SVN `tags/0.8.2` (both equal to the build) and the plugin page (200); the GitHub release's zip SHA-256 after download, equal to the build.
- Decided by Maurice: push, tag and release; he committed to SVN.

## 2026-11-23 — Bundle c2pa-verifier v0.11.5
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "werk de WordPress-plugin bij naar 0.11.5"; the plan: "ja akkoord".
- Produced:
  - the lock on v0.11.5 (from v0.11.0); `composer.json` stays on `^0.11`;
  - `MaintenanceCheckTest` reads `v0.11.5`;
  - SPEC-006 amendment 28;
  - `tests/wpcs-verifier-baseline.json`: `verifier` v0.11.5,
    `ExceptionNotEscaped` 846 to 847, the `about` text.
- Measured:
  - `MaintenanceCheckTest` red on the v0.11.0 lock, green after.
  - The plugin's `Checker` and `Outcome` over the verifier's 702 JPEG,
    PNG and WebP fixtures (at `88a1202`), DigiCert on and off, under both
    versions: 1,404 runs, 0 exceptions. Each side loaded its own copied
    vendor tree.
    - 11 timestamp probes move alike in both modes, `Invalid` to `Valid`
      (0.11.4).
    - Two `expired-signer-tsa-leaf-*` probes lose
      `signingCredential.invalid` from their codes.
    - No `Trusted` verdict moves; `error` runs stay 10.
  - WPCS on both versions' `src/` (without `src/Cli`): +1
    `ExceptionNotEscaped`, in `Verifier/Verifier.php` (0.11.2's refusal
    of a validation time; a fixed text and the caller's time).
  - `composer check` (134 passed), integration (287) and multisite (9)
    green.
  - The release suite followed the commit, on a build of `7d67fb0`: 17
    passed, AC4 within the new baseline. A first attempt ran no test: the
    release environment was not started. The commit was pushed before the
    suite had run. CI on it: 9 of 9.
- Reasoned: no plugin code changes; the one code the plugin reads by
  name (`signingCredential.untrusted`, alone) is unaffected.
- Decided by Maurice: the update and the plan; amendment 28 and the one new
  finding ("goedgekeurd, commit en draai de release-suite").

## 2026-11-23 — Release 0.8.3
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "push maar en bereid release 0.8.3 voor".
- Produced: version 0.8.3 in the plugin header and `readme.txt` (Stable tag, changelog: bundles c2pa-verifier 0.11.5); the 7d67fb0 entry now records the release suite.
- Measured: `readme.txt` 10,160 bytes (ReadmeTest's limit is 10,180; a longer changelog line was red at 10,186); `composer check` (134 passed); the release suite on a build of this commit (the build reads the commit, not the working tree).
- Decided by Maurice: release 0.8.3 prepared; push, SVN, tag and GitHub release wait for his word.

## 2026-11-23 — Record the 0.8.3 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, push, tag en release 0.8.3 maar"; "ja, zet de SVN-werkmap klaar"; "svn commit is gedaan, controleer en leg vast".
- Produced: the push of `4eefb5f`; tag `v0.8.3` and the GitHub release with the zip; a sparse SVN working copy with `trunk/` replaced by the build and `tags/0.8.3` copied; the 0.8.3 entry in `notes/wporg-submission.md` §5.
- Measured: the release suite on `4eefb5f` (17 passed) before the push; CI run 45151768203 (9 of 9); the GitHub release's zip SHA-256 after download, equal to the build; `diff -r` of `trunk/` and `tags/0.8.3` with the build before the commit; after r3818335, the plugin API (0.8.3), the public download and exports of SVN `trunk/` and `tags/0.8.3` (all equal to the build) and the plugin page (200, 0.8.3).
- Decided by Maurice: push, tag and release; he committed to SVN.

## 2026-11-27 — Bundle the C2PA trust lists of 2026-11-26
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "stel amendement 4 op", then "goedgekeurd, voer amendement 4 uit".
- Produced: `trust/C2PA-TRUST-LIST.pem` and `C2PA-TSA-TRUST-LIST.pem`
  from `c2pa-org/conformance-public` `c68494b`, unchanged;
  `TrustConfig::LIST_DATE` and `LIST_COMMIT`; `trust/README.md`; the tests
  that name the list (`TrustConfigTest`, `TrustTest`,
  `MaintenanceCheckTest`); SPEC-004 amendment 4.
- Measured: the certificate subjects and SHA-256 fingerprints of old and
  new lists. Signer list 33 to 34: *Aretiico C2PA Issuing CA G1* added;
  Verimago LLC's May 2026 root and issuing CA replaced by the pair issued
  2026-11-12. The TSA list is unchanged (24). The unit tests red on the
  new date, commit and stale boundary (4 failed), then green (134); the
  verifier's 702 JPEG, PNG and WebP fixtures under old and new lists,
  DigiCert on and off (2,808 runs, 0 exceptions, 0 state moves; five
  truncated fixtures `unreadable` under both), and the same probe against
  a signer list cut to one certificate (4 moves), so the probe sees a
  change. No fixture is signed under Verimago or Aretiico.
- Reasoned: the first bundle that removes certificates, so a file signed
  under the old Verimago pair can go from `Trusted` to `Valid` on a new
  check; one signed under the new pair or Aretiico can go up. No fixture
  exercises either. Earlier entries keep their recorded source.
- Decided by Maurice: the update (amendment 4 approved 2026-11-27).

## 2026-11-27 — Release 0.8.4
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "push het en sluit #6", then "maak release 0.8.4".
- Produced: version 0.8.4 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles the C2PA trust list of 2026-11-26); issue #6
  closed (v0.11.5 is bundled since 0.8.3).
- Measured: `readme.txt` 10,173 bytes (ReadmeTest's limit is 10,240);
  `Tested up to: 7.1` against api.wordpress.org (latest 7.1.5);
  `composer check` (134 passed).
- Decided by Maurice: release 0.8.4.

## 2026-11-27 — Record the 0.8.4 release
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "svn commit gedaan, controleer het".
- Produced: the 0.8.4 entry in `notes/wporg-submission.md`.
- Measured: before the SVN commit, the integration (287), multisite (9)
  and Release (17) suites on `584adf5`, CI 9 of 9 on it, tag `v0.8.4`, and
  the GitHub release zip equal to the build by SHA-256. After it: SVN
  r3829284; the exports of `trunk/` and `tags/0.8.4` and the public
  download equal to the build (`diff -r` empty); the plugin API at 0.8.4;
  the plugin page 200 with 0.8.4.
- Decided by Maurice: push, tag, GitHub release; the SVN commit (his).

## 2026-12-07 — Bundle c2pa-verifier v0.12.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "moet de nieuwe verifier hier niet in?"; the plan: "ja"; the
  amendments and findings: "akkoord, keur beide amendementen en de 17
  meldingen goed".
- Produced:
  - `composer.json` on `^0.12`, the lock on v0.12.1 (from v0.11.5);
  - `MaintenanceCheckTest` reads `v0.12.1`;
  - SPEC-006 amendment 29; SPEC-036 amendment 2 (AC4: two wrappers in a
    text are "No Content Credentials", `none`, where they were `Invalid`);
  - `TextTest` AC4 asserts `none`, no codes and "No Content Credentials";
  - `tests/wpcs-verifier-baseline.json`: `verifier` v0.12.1,
    `ExceptionNotEscaped` 847 to 862, `base64_encode` 12 to 13,
    `base64_decode` 5 to 6, the `about` text;
  - `tests/Fixtures/README.md`: the two-wrapper text's verdict.
- Measured:
  - `MaintenanceCheckTest` and `TextTest` AC4 red on the v0.11.5 lock,
    green after.
  - The plugin's `Checker` and `Outcome` over every verifier fixture (at
    `7ae592d`) whose extension the plugin checks (JPEG, PNG, GIF, WebP,
    WAV, MP3, FLAC, TXT with the text reader on): 915 files, DigiCert on
    and off, under both versions: 1,830 runs, 0 exceptions. Each side
    loaded its own copied vendor tree; the locks differ only in the
    verifier.
    - 9 probes move alike in both modes: a data box twin `Valid` to
      `Invalid`; a zeroed redaction placeholder and the same chain under
      two labels `Invalid` to `Valid`; four damaged or two-wrapper texts
      `Invalid` to `none`; two stay `Invalid` with other codes.
    - No `Trusted` verdict moves; `error` runs stay 38; the ML-DSA probes
      do not move (ML-DSA stays off).
  - WPCS on both versions' `src/` (without `src/Cli`; 0.11.5 equals the
    baseline): +15 `ExceptionNotEscaped` net, +1 `base64_encode`, +1
    `base64_decode`, all reviewed in amendment 29.
  - `composer check` (134 passed), integration (287) and multisite (9)
    green.
  - The release suite was not run: the build packs `HEAD`, so it needs
    the commit.
- Reasoned: no plugin code changes; the plugin builds `new Verifier` with
  named arguments, so ML-DSA stays off and verdicts keep matching the
  command line's defaults and `c2patool`.
- Decided by Maurice: the update, both amendments and the 17 WPCS findings.

## 2026-12-08 — Release 0.8.5
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "ja, bereid 0.8.5 voor".
- Produced: version 0.8.5 in the plugin header and `readme.txt` (Stable
  tag, changelog: bundles c2pa-verifier 0.12.1, which follows C2PA 2.5 for
  a text with two or broken wrappers).
- Measured: `readme.txt` 10,178 bytes (SPEC-037 AC6 caps it at 10,180; a
  first, longer changelog line gave 10,196 and failed that test);
  `Tested up to: 7.1` against api.wordpress.org (latest 7.1.5);
  `composer check` (134 passed). Release suite: `ReleaseTest` green
  (Plugin Check, WPCS baseline); `PreviewTest` (SPEC-024) AC2, AC3 and AC7
  fail: the queue stays pending after the blueprint's
  `wp cron event run --due-now`. The submitted 0.8.4 zip fails the same
  way today, also on WordPress 7.1.4, so the verifier update is not the
  cause; running `wp cron event run tracefern_check` by name gives the
  right verdicts under 0.12.1. Ruled out: the three update jobs due
  before it, and the `doing_cron` lock. Cause not found.
- Reasoned: visitors of the Live Preview still get verdicts on their first
  admin page, through the blueprint's must-use plugin (AC6 green).
- Decided by Maurice: release 0.8.5 now; the preview failure is a separate
  issue and step ("optie 2, ga door met 0.8.5").

## 2026-12-16 — Bundle c2pa-verifier v0.13.1
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: "kan je verifier 0.13.1 integreren"; the plan, the amendment and
  the 82 WPCS findings: "ja".
- Produced:
  - `composer.json` on `^0.13`, the lock on v0.13.1 (from v0.12.1);
  - `MaintenanceCheckTest` reads `v0.13.1`;
  - SPEC-006 amendment 30;
  - `tests/wpcs-verifier-baseline.json`: `verifier` v0.13.1,
    `ExceptionNotEscaped` 862 to 944, the `about` text.
- Measured:
  - `MaintenanceCheckTest` red on the v0.12.1 lock, green after.
  - The plugin's `Checker` and `Outcome` over 986 verifier fixtures,
    DigiCert on and off, under both versions: 1,972 runs a side, 0
    exceptions. 54 files move, all new probes of the verifier: 8 `Invalid`
    to `Valid`, 4 `Valid` to `Invalid`, 42 stay `Invalid` with another
    code. No `Trusted` verdict moves. The plugin's own 33 fixtures: none
    moves.
  - `composer check` (134 passed) and multisite (9) green, on WordPress
    7.2 for multisite.
  - Integration on WordPress 7.2, which the test environment now fetches:
    286 passed, 1 failed. `AudioTest` AC5 "an Ogg" fails in
    `wp media import`: WordPress's own Ogg reader gives PHP warnings on the
    test's cut-off file, and they precede the ID the helper reads. It fails
    the same way with verifier 0.12.1. Not fixed here.
  - A first run had 5 failures, the same 5 under 0.12.1: the other four
    were 403s because the environment's database still had to be upgraded
    to 7.2 (`wp core update-db`).
  - The release suite was not run: the build packs `HEAD`, so it needs
    the commit.
- Reasoned: no plugin code changes; the new `format` value and codes pass
  through as text, and TIFF uploads stay unchecked.
- Decided by Maurice: the update, the amendment and the 82 WPCS findings.

## 2026-12-17 — Tested up to WordPress 7.2
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: repair the Ogg test and set `Tested up to` to 7.2, as a separate
  local commit: "ja".
- Produced:
  - `readme.txt`: `Tested up to: 7.2`; `Requires at least` stays 7.1;
  - `MaintenanceCheckTest` reads `7.2`;
  - `AudioTest` AC5: the made Ogg is now three whole pages
    (identification, comment, last with a sample count) instead of a first
    page and zeros. What the test asserts is unchanged.
- Measured:
  - `MaintenanceCheckTest` red on `7.1`, green after. The Ogg case was red
    on WordPress 7.2 (see 2026-12-16), green after.
  - On WordPress 7.2, PHP 8.3: integration 287 passed; `composer check`
    134 passed; multisite 9 passed on 2026-12-16, not repeated (only test
    files and `readme.txt` changed since).
  - `readme.txt` stays 10,178 bytes.
- Not measured: the release suite (Plugin Check, the live preview) on 7.2.
- Decided by Maurice: the step.

## 2026-12-17 — The live preview checks its demo images again
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: approval of SPEC-024 amendment 2 and to build it: "ja".
- Produced:
  - SPEC-024 amendment 2, approved, with a correction on AC7;
  - the blueprint's last step runs `wp cron event run tracefern_check`
    where it ran `--due-now`, which WP-CLI 3.0 skips in Playground;
  - `BlueprintTest` AC1 (amendment 2);
  - `PreviewTest`: its log of admin pages skips WP-CLI commands. WP-CLI 3.0
    runs `wp plugin deactivate` in the admin context, and AC7 counted that
    as a fourth page. What AC7 asserts is unchanged.
- Measured:
  - `BlueprintTest` AC1 (amendment 2) red on the old step, green after.
  - Release suite on WordPress 7.2 with the build of `814ad66` (verifier
    0.13.1): first 16 passed and AC7 failed, after the log's fix 17 passed;
    Plugin Check and the WPCS baseline are green.
  - `composer check`: 135 passed.
- Not measured: the live preview on WordPress.org in a browser. It changes
  only when the blueprint goes to SVN `assets/blueprints/`.
- Decided by Maurice: the amendment.

## 2026-12-17 — Release 0.8.5 prepared again
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: prepare 0.8.5 without pushing or publishing: "ja".
- Produced: the 0.8.5 changelog line now names verifier 0.13.1 and
  WordPress 7.2. The version stays 0.8.5: it was committed on 2026-12-08
  but never tagged or published.
- Measured: WordPress.org serves 0.8.4; `readme.txt` is 10,180 bytes, the
  most SPEC-037 AC6 allows; `composer check` 135 passed. The release suite
  runs on the build of this commit and is recorded with the release.
- Decided by Maurice: the preparation.

## 2026-12-17 — 0.8.5 released
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: push, tag and GitHub release when CI is green: "ja"; after
  Maurice's SVN commit: "gelukt".
- Produced: tag `v0.8.5` and the GitHub release on `e481b79`; the SVN
  working copy Maurice committed as r3874438; the record in
  `notes/wporg-submission.md`.
- Measured: CI 9 of 9 green; the GitHub zip, the public download, SVN
  `trunk/` and `tags/0.8.5` hold the build's files; the plugin page and
  the plugin API say 0.8.5. The live preview was not opened in a browser.
- Decided by Maurice: the push, the tag, the releases.

## 2026-12-17 — Pint 1.33
- Model: Claude Opus 5.5, Claude Code CLI
- Asked: update Pint past its advisory: "ja".
- Produced: `laravel/pint` on `^1.33`, the lock on v1.33.0 (from v1.32.1,
  which falls under GHSA-x3fj-vxgr-g763: a file write outside the project).
- Measured: `composer audit` names no advisory, where it named this one;
  `composer check` green (135 passed), no file restyled; the lock changes
  no other package. Pint is a development tool and is not in the zip.
- Decided by Maurice: the update.
