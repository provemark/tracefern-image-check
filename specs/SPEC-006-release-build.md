# SPEC-006: The release build

| Field      | Value                                             |
|------------|---------------------------------------------------|
| Status     | implemented                                       |
| Author     | Maurice van Loon                                  |
| Approved   | Maurice van Loon, 2026-09-26                      |
| Supersedes | —                                                 |

> Lifecycle: `draft` → maintainer approves → `approved` → tests-first →
> `implemented` (Traceability filled). No implementation code while `draft`.
> Only the Traceability section of an `approved` spec may change without a new
> approval; everything else needs a proposed amendment.

## Problem

Everything so far runs in the development environment, where `vendor/`
comes from `composer install` and the plugin is a mapped folder. A site
owner installs a zip. `notes/m5-packaging.md` measured what a zip built
naively would hold: the repository's tests, specs and tooling, and a
4.0 MB `vendor/` of which only the verifier's `src/` (680 KB), its
`LICENSE` and Composer's autoloader run. It also measured that Plugin Check
never scans `vendor/`, and that the WordPress Coding Standards' security
sniffs give 641 findings on the verifier's `src/`, none of which points at
a hole in how the plugin uses it (reasoned).

Decisions this spec follows (Maurice, 2026-09-26): the zip carries only
what runs; the shipped verifier is checked with the WPCS security sniffs
directly; findings go to Maurice, and to the verifier as issues when they
are real. `NOTES.md` (Temporary measures): the Plugin Check test's list of
excluded development files is replaced by checking the build.

## Scope

**In scope**

- `.gitattributes` with `export-ignore` for everything that does not ship.
- `composer build`: `git archive` of `HEAD` into
  `build/provemark-c2pa-check/`, `composer install --no-dev
  --optimize-autoloader` there, the verifier trimmed to `src/`, `LICENSE`
  and `composer.json`, and `build/provemark-c2pa-check.zip`.
- A second, clean wp-env (`.wp-env.release.json`, its own port) with no
  mapping: WordPress, Plugin Check, and the built zip as its only other
  plugin.
- Plugin Check on that build, with no excluded files (replacing the
  exclusion list in `tests/Integration/PluginCheckTest.php`).
- A WPCS security scan of the build's `vendor/provemark/c2pa-verifier/src`
  against a reviewed baseline (`tests/wpcs-verifier-baseline.json`: count
  per sniff for v0.2.3); a new sniff or a higher count fails.
- In CI: build, start the clean environment, run the release tests, on one
  PHP version.
- Screenshots of the column, the details and the settings page for the
  README (`docs/screenshots/`), not shipped.

**Out of scope** (each needs its own spec before it may be built)

- A GitHub release, a tag, or a wordpress.org submission (each needs
  Maurice's explicit go).
- Changing the verifier; its findings become issues there.

## Behavior

Acceptance criteria as Given/When/Then. Each is individually testable and will be
covered by a Pest test tagged `->group('SPEC-006')`, in `tests/Unit` when it
needs no WordPress and in `tests/Integration` (wp-env, WP-CLI) when it does.
At least one criterion MUST be an error / malformed-input path. This project
fails closed: it never shows a verdict the verifier did not give, a failure
is stored as state `error` with a reason, and the upload always proceeds.
Everything read from a file is untrusted text; a criterion that displays it
says how it is escaped.

- **AC1 — the zip holds what runs, and nothing else**
  - Given `composer build` on a clean checkout
  - When the zip's file list is read
  - Then it has one top folder `provemark-c2pa-check/` with the main file,
    `uninstall.php`, `readme.txt`, `README.md`, `LICENSE`, `composer.json`
    (amendment 1), `src/`, `trust/` and `vendor/` (Composer's autoloader and the verifier's `src/`,
    `LICENSE`, `composer.json`), and none of `tests/`, `specs/`, `notes/`,
    `.github/`, `AI-LOG.md`, `NOTES.md`, `package.json`, `composer.lock`,
    `.wp-env*.json`, `phpstan.neon`, `phpunit.xml`, `pint.json`, dotfiles,
    `*.key`, or the verifier's `src/Cli/` (amendment 4)

- **AC2 — the zip installs and works on a clean WordPress**
  - Given the clean environment with the built zip installed and active
  - When `fixture-signed.jpg` and the Pixel 10 photo are uploaded
  - Then their entries are `Valid` and `Trusted`, equal to the CLI with the
    default settings, and the settings page renders

- **AC3 — Plugin Check passes on the build, with nothing excluded**
  - Given the installed build
  - When `wp plugin check provemark-c2pa-check` runs without exclusions
  - Then it reports no errors and no warnings

- **AC4 — the shipped verifier matches its reviewed WPCS baseline** *(error path)*
  - Given the build's verifier `src/` and the baseline
  - When the WPCS security sniffs run
  - Then every sniff's count is at most its baseline count and no sniff
    outside the baseline appears; a planted `echo $_GET['x'];` in a copy
    makes the test fail

- **AC5 — a build without its verifier fails loudly** *(error path)*
  - Given a build whose `vendor/` is missing
  - When it is activated on the clean WordPress
  - Then it stays active, shows the "bundled libraries are missing" notice,
    and no upload gets an entry (M0.2's behaviour, now on the zip)

## References

- WordPress: [Plugin Check](https://wordpress.org/plugins/plugin-check/),
  [plugin readme](https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/);
  WPCS 3 security sniffs; Composer `--no-dev`, `git archive` and
  `.gitattributes` `export-ignore`.
- Oracle: `unzip -l` of the zip; Plugin Check 2.1.0 on the clean
  environment; PHPCS with WPCS 3; the verifier CLI with the default
  settings. Measured in `notes/m5-packaging.md`.
- Reasoned: that wp-env installs a zip listed under `plugins` in a
  `--config` file and gives that environment its own Compose project; to
  be measured first.

## API sketch

```text
composer build          → build/provemark-c2pa-check.zip
npm run release:start   → wp-env start --config .wp-env.release.json
composer test:release   → pest --testsuite=Release (tests/Release/)
```

## Open questions

None. Resolved by Maurice on 2026-09-26, as proposed in the draft:

- WPCS as a dev dependency: `wp-coding-standards/wpcs` ^3 under
  `require-dev`, run by the release test on the build only.
- The release job in CI runs on PHP 8.3, the lowest supported.

## Amendments

1. **2026-09-26, approved by Maurice van Loon.** AC1 listed
   `composer.json` among what must not ship. Plugin Check 2.1.0 warns
   `missing_composer_json_file` on the build: a `vendor/` directory
   without `composer.json` (a wordpress.org review guideline, so reviewers
   can see the dependencies). `composer.json` now ships; `composer.lock`
   does not.

2. **2026-09-26, approved by Maurice van Loon** with SPEC-009. The
   verifier ships prefixed, in `vendor-prefixed/provemark/c2pa-verifier/`
   (`src/`, `LICENSE`, `composer.json`), not in `vendor/provemark/`. AC1's
   required and forbidden paths and AC4's scanned path
   (`vendor-prefixed/provemark/c2pa-verifier/src`) follow the move; the
   WPCS baseline is unchanged (641 findings in 10 sniffs).

3. **Withdrawn 2026-09-26 by Maurice van Loon**, the same day: the header
   was removed to keep the plugin wordpress.org-ready (decision 2), and
   AC3 is "no errors or warnings" again. What it said: approved with `Update URI: false`
   (see `NOTES.md`). Plugin Check reports that header as an ERROR,
   `plugin_updater_detected`, because wordpress.org does not allow it.
   While the header is in the plugin, AC3 requires exactly that one
   finding and nothing else (ignoring it would make Plugin Check print
   nothing, not even "Checks complete"). Before a wordpress.org
   submission the header goes and AC3 is "no errors or warnings" again.

4. **2026-09-27, approved by Maurice van Loon.** The
   verifier's command-line tool (`src/Cli/`, one file, `Command.php`) no
   longer ships. The plugin never uses it (measured: no reference in
   `src/`, the main file or the rest of the verifier's `src/`), and it
   holds 13 of the 641 WPCS findings (`fopen`/`fwrite`/`fclose`,
   `file_get_contents`, two `set_error_handler`). The build removes it
   from `vendor/provemark/c2pa-verifier/src/` after `composer install`
   and regenerates the autoloader before Strauss runs, so no classmap or
   alias refers to it (measured in a scratch build on 2026-09-27: no
   autoload file mentions `Cli`; `fixture-signed.jpg` still `Valid`).
   - AC1: `vendor-prefixed/provemark/c2pa-verifier/src/Cli/` is among what
     must not ship.
   - AC4: the baseline drops to 628 findings in 6 sniffs
     (`ExceptionNotEscaped` 608, `base64_encode` 5, `base64_decode` 3,
     `set_error_handler` 4, `fread` 6, `json_encode` 2); verifier v0.2.3.

5. **2026-09-27, approved by Maurice van Loon after his review.** The
   bundled verifier moves to v0.2.4, a security release. AC4's baseline
   rises from 628 to 636 findings in the same 6 sniffs:
   `ExceptionNotEscaped` 608 → 616, every other count unchanged, verifier
   v0.2.4. Measured by running the sniff over the verifier's `src/` at
   both tags: all eight new findings are in `Manifest/Manifest.php`, four
   on each of two new exception messages (a JSON assertion over the size
   limit, and one over the item budget). They are exception messages,
   not output; the plugin shows no verifier exception message except
   `TrustException`'s, through `esc_html`.

6. **2026-09-27, approved by Maurice van Loon** with SPEC-016. `README.md`
   no longer ships: it is the GitHub page, and in the zip it said "not
   released yet" and linked to folders that do not ship. AC1 moves it from
   what must ship to what must not; `readme.txt` is the plugin's
   documentation on wordpress.org.

7. **2026-09-27, approved by Maurice van Loon after his review.** The
   bundled verifier moves to v0.2.5, a security release. AC4's baseline
   rises from 636 to 641 findings in the same 6 sniffs:
   `ExceptionNotEscaped` 616 → 621, every other count unchanged, verifier
   v0.2.5. Measured by running the sniff over the verifier's `src/` at
   both tags:
   - three findings in `Cose/CoseSign1.php`, the chain-placement
     refusals of the verifier's SPEC-047 (a missing-chain message
     replaced by a longer one);
   - two in `Trust/CertificateExtensions.php`, a certificate whose
     extensions cannot be read.

   They are exception messages, not output. The plugin shows no verifier
   exception message except `TrustException`'s, through `esc_html`.

8. **2026-09-28, approved by Maurice van Loon after his review.** The
   bundled verifier moves to v0.2.6, a security release. AC4's baseline
   rises from 641 to 642 findings in the same 6 sniffs:
   `obfuscation_base64_decode` 3 → 4, every other count unchanged,
   verifier v0.2.6. The new finding is `Trust/Certificate.php`'s
   `rsaExponent()` (the verifier's SPEC-049), which decodes the PEM of a
   certificate's public key to read its RSA exponent from the DER, as the
   three existing findings decode PEM. It decodes key material the file
   carries; nothing is executed.

9. **2026-09-30, approved by Maurice van Loon after his review.** The
   bundled verifier moves to v0.2.7 (its SPEC-050: a short read is not the
   end of the file). AC4's baseline falls from 642 to 638 findings in the
   same 6 sniffs: `file_system_operations_fread` 6 → 2, every other count
   unchanged, verifier v0.2.7. The five single `fread()` calls of v0.2.6
   now go through one helper, `Container/Read.php`, which reads in a loop;
   the other finding is `Hash/BmffHashCheck.php`'s range digest, a loop
   already. Nothing new is read or executed.

10. **2026-09-30, approved by Maurice van Loon after his review.** The
    bundled verifier moves to v0.2.8 (its SPEC-051, SPEC-052 and SPEC-053;
    SPEC-052 fixes a wrong `Trusted`). AC4's baseline rises from 621 to
    634 `WordPress.Security.EscapeOutput.ExceptionNotEscaped` findings;
    every other count is unchanged. All 13 are in
    `Hash/BmffHashCheck.php` (21 → 34, measured per file on v0.2.7 and
    v0.2.8), in six new exception messages: the merkle map's `alg` not
    text or not one of the three, the range digest's guard, and the three
    exclusion limits. Two of them carry text from the file (a hash
    algorithm name, an exclusion's `xpath`). They become a status
    explanation, which the plugin escapes where it shows one. Nothing new
    is read or executed.
11. **2026-10-05, approved by Maurice van Loon after his review.** The
    bundled verifier moves to v0.3.0 (WAV, AVI, MP3 and FLAC, which this
    plugin does not check, and a fix for a wrong `Trusted` under a name
    constraint, present since v0.2.5). AC4's baseline rises from 634 to
    695 `WordPress.Security.EscapeOutput.ExceptionNotEscaped` findings and
    from 5 to 6 `WordPress.PHP.DiscouragedPHPFunctions.obfuscation_base64_encode`;
    every other count is unchanged. Measured per file on v0.2.9 and
    v0.3.0: `Container/RiffManifestStoreExtractor.php` 0 → 38 (the walk
    WebP, WAV and AVI now share), `Container/WebpManifestStoreExtractor.php`
    26 → 0 (moved into it), `Container/Id3ManifestStoreExtractor.php`
    0 → 36 (MP3 and FLAC), `Cose/PublicKey.php` 7 → 20 and one more
    `base64_encode` (an RSA-PSS public key read as rsaEncryption, built as
    PEM). The messages quote bytes from the file only as hex or printable
    characters; they become a status explanation, which the verifier keeps
    UTF-8 since v0.3.0 and the plugin escapes where it shows one. Nothing
    new is read or executed.
12. **2026-10-06, approved by Maurice van Loon after his review.** The bundled verifier moves to v0.4.0
    (GIF, which this plugin now checks, SPEC-035). AC4's baseline rises
    from 695 to 721 `WordPress.Security.EscapeOutput.ExceptionNotEscaped`
    findings; every other count is unchanged. Measured per file on
    `git archive` of v0.3.0 and v0.4.0 (`vendor/` equal to v0.4.0's
    `src/`): `Container/GifManifestStoreExtractor.php` 0 → 23 (the new
    reader), `Container/Id3ManifestStoreExtractor.php`,
    `IsobmffManifestStoreExtractor.php`, `JpegManifestStoreExtractor.php`
    and `PngManifestStoreExtractor.php` one more each (each rethrows its
    fault with `withStoreReached()`, the verifier's step 253),
    `Container/RiffManifestStoreExtractor.php` one fewer. The new messages
    carry numbers, and a byte of the file only as hex; they become a
    status explanation, which the plugin escapes where it shows one.
    Nothing new is read or executed.
13. **2026-10-07, approved by Maurice van Loon after his review.** The bundled verifier moves to v0.5.0
    (plain text, which this plugin now checks, SPEC-036). AC4's baseline
    rises from 721 to 744 `WordPress.Security.EscapeOutput.ExceptionNotEscaped`
    findings and from 2 to 4 `WordPress.WP.AlternativeFunctions.file_system_operations_fread`;
    every other count is unchanged. Measured per file with the same sniffs
    on `git archive` of v0.4.0 and on v0.5.0's `src/` from `vendor/`, both
    without `src/Cli` (v0.4.0 gave the baseline's counts exactly):
    `Container/PlainTextManifestStoreExtractor.php` 0 → 22 (21 messages,
    one `fread` in `isText()`) and `Container/SelectorReader.php` 0 → 3
    (two messages, one `fread` in `fill()`), the new text reader. The new
    messages carry numbers, offsets and fixed text, one of them PHP's own
    `preg_last_error_msg()`, never bytes of the file; they become a status
    explanation, which the plugin escapes where it shows one. The two reads
    take the stream in pieces of 64 KiB. Nothing new is executed.
    `MaintenanceCheckTest` reads `v0.5.0` from the lock.
14. **2026-10-08, approved by Maurice van Loon.** The bundled verifier moves to v0.5.1,
    a security release: a trust anchor outside its own validity no longer
    vouches for a signer, and only the active manifest's own signer makes
    a file `Trusted`. Measured for this plugin: every one of the 53
    bundled anchors is valid today (the earliest expires 2030-05-08), and
    all 601 files of the verifier's fixtures give byte-identical results
    under 0.5.0 and 0.5.1 with the plugin's bundled settings, DigiCert on
    and off (1,202 runs); the fix reaches custom trust settings only.
    AC4's baseline is unchanged: the same sniffs on v0.5.0's and v0.5.1's
    `src/` (without `src/Cli`) give 744 `ExceptionNotEscaped` and 4
    `fread` each. `composer.json` requires `^0.5.1`;
    `MaintenanceCheckTest` reads `v0.5.1` from the lock.
15. **2026-10-08, approved by Maurice van Loon.** The bundled verifier moves to v0.5.2,
    a security release: a certificate authority without keyUsage no
    longer issues. Measured for this plugin: none of the 53 bundled
    anchors lacks keyUsage, and all 604 files of the verifier's fixtures
    give byte-identical results under 0.5.1 and 0.5.2 with the plugin's
    bundled settings, DigiCert on and off (1,208 runs); the fix reaches
    custom trust settings only. AC4's baseline is unchanged (744
    `ExceptionNotEscaped`, 4 `fread`, measured on v0.5.2's `src/` without
    `src/Cli`). `composer.json` requires `^0.5.2`; `MaintenanceCheckTest`
    reads `v0.5.2` from the lock.
16. **2026-10-09, approved by Maurice van Loon.** The bundled verifier moves to v0.5.3.
    It refuses four kinds of certificate or manifest box that 0.5.2 accepted: a
    TSA leaf off the certificate profile, a JUMBF description box without
    Requestable, a serial number that is not positive, and RSASSA-PSS
    parameters outside SHA-256/384/512 or with another MGF1 hash. Two of
    these gave `Trusted` for certificates issued as they are. Measured for
    this plugin: the verifier's 483 JPEG, PNG and WebP fixture files under the
    bundled settings, DigiCert on and off (966 runs), under 0.5.2 and 0.5.3.
    36 runs move, all from `Valid` to `Invalid`, all synthetic probes of the
    verifier's timestamp and trust matrices. No real file moves. AC4's
    baseline: one more `ExceptionNotEscaped` (745), the new message in
    `Jumbf/JumbfParser.php`, whose only value is an integer offset; the other
    counts are unchanged (measured on v0.5.3's `src/` without `src/Cli`).
    `composer.json` requires `^0.5.3`; `MaintenanceCheckTest` reads `v0.5.3`
    from the lock.
17. **2026-10-09, approved by Maurice van Loon.** The bundled verifier moves to v0.6.0,
    the release that checks the rest of the C2PA 2.4 validator rules this
    plugin's formats meet: cloud data, the time-stamp assertion, the
    alternative content representation, revocation beyond the signer's own
    staple, the certificate profile above the signer, duplicate and
    malformed manifest labels. Measured for this plugin: the verifier's 547
    JPEG, PNG and WebP fixture files under the bundled settings, DigiCert on
    and off (1094 runs), under 0.5.3 and 0.6.0. 22 files move state, all
    synthetic probes of the verifier (manifest, revocation, profile and
    chain probes): 21 from `Valid` to `Invalid`, and `type-c2md.png` from
    `Invalid` to `Valid` (the c2md box type is now read, as `c2patool`
    does). Three more probes keep their state and change codes. No real
    file moves state or codes. AC4's baseline: nine more
    `ExceptionNotEscaped` (754). Four are in the plain-text reader's new
    messages, whose values are integers (offsets, lengths, a version). Five
    are in the two new label refusals (`Manifest/Manifest.php`,
    `Manifest/ManifestStore.php`), whose value is the manifest label from
    the file; the plugin stores and shows status codes only, never a
    verifier message, so no label reaches output. The other counts are
    unchanged (measured on v0.6.0's `src/` without `src/Cli`).
    `composer.json` requires `^0.6`; `MaintenanceCheckTest` reads `v0.6.0`
    from the lock. SPEC-036 amendment 1 follows the new text code.
18. **2026-10-13, approved by Maurice van Loon.** The bundled verifier moves to v0.6.1.
    It reads an icon stored in a data box, the mechanism of earlier C2PA
    versions, and checks its hash, where 0.6.0 refused it. Real files have
    one: the Drupal module C2PA Sign 1.4.11 stores the site's logo that way
    in every manifest it writes. Measured for this plugin: the verifier's
    552 JPEG, PNG and WebP fixture files under the bundled settings,
    DigiCert on and off (1,104 runs), under 0.6.0 and 0.6.1. 2 runs move
    state, both of `databox/c2pasign-logo.png`, the real C2PA Sign file,
    from `Invalid` to `Valid` (its signer is not on the bundled list). The
    four synthetic data-box probes stay `Invalid`; one changes its code
    from `assertion.missing` to `assertion.hashedURI.mismatch`. No other
    file changes state or codes. AC4's baseline is unchanged (the release
    suite passes on v0.6.1's `src/` without `src/Cli`). `composer.json`
    keeps `^0.6`; `MaintenanceCheckTest` reads `v0.6.1` from the lock.

19. **2026-10-13, approved by Maurice van Loon.** The bundled verifier moves to v0.7.0,
    a minor: a data hash (or a BMFF hash) may no longer leave the image outside
    what is signed (its SPEC-068, SPEC-069, SPEC-071), Pixel Camera video
    verifies (SPEC-072), and an ingredient failure a signer acknowledged is
    reported as an informational line (SPEC-070, `ValidationStatus::$acknowledged`).
    The plugin reads `validation_status` (failures only) and an ingredient
    delta's `failure` list, so the acknowledged lines change nothing it reads.
    Measured for this plugin through its own `Outcome` (state, codes, AI
    history): the verifier's 563 JPEG, PNG and WebP fixture files under the
    bundled settings, DigiCert on and off (1,126 runs), under 0.6.1 and 0.7.0,
    0 exceptions. 16 runs move state, all eight attack files of the verifier's
    `exclusion-coverage/` (the five PNG and three JPEG shapes whose hash leaves
    the image out), from `Valid` to `Invalid`; their throw-away signer is not
    on the bundled list, hence `Valid` before, not `Trusted`. Two more files,
    `binding/exclusion-extra.png` and `binding/exclusions-unsorted.png`, keep
    `Invalid` and change their codes. Nothing else changes, the AI history
    included. `composer.json` moves to `^0.7`; `MaintenanceCheckTest` reads
    `v0.7.0` from the lock (red on `v0.6.1`, green after). AC4's baseline
    rises by fifteen `ExceptionNotEscaped` (754 to 769), reviewed: twelve in
    the new JPEG segment walk (`JpegExclusionAllowance`: offsets, lengths and
    marker bytes, integers or hex only), two in `StreamReader::seek()` (an
    offset and a fixed noun), and one in `BmffHashCheck`'s refused-exclusion
    message (the xpath from the file). The plugin keeps only failure codes
    (`Outcome::failureCodes()`) and never shows a verifier message, so none
    of them reaches a page.

20. **2026-10-22, approved by Maurice van Loon.** The bundled verifier moves to v0.7.1,
    a patch: an ingredient failure counts as acknowledged only when the
    signer recorded it under `failure` (its SPEC-070 amendment 2, C2PA 2.4
    §18.16.12.4.3). A failure a v3 ingredient assertion files under
    `success` or `informational` used to be acknowledged; it now stays a
    failure, so the file reads `Invalid`. `src/` changes in one file
    (`Verifier/IngredientManifestCheck.php`), with no new message.
    Measured for this plugin through its own `Outcome` (state, codes, AI
    history): the verifier's 566 JPEG, PNG and WebP fixture files (its 563
    of amendment 19 and the three new `acknowledged-kind/` files) under the
    bundled settings, DigiCert on and off (1,132 runs), under 0.7.0 and
    0.7.1, 0 exceptions. 4 runs move state, the two crafted files
    `acknowledged-kind/recorded-success.jpg` and
    `recorded-informational.jpg`, from `Valid` to `Invalid` with
    `claimSignature.mismatch` (and `signingCredential.untrusted`: their
    throw-away signer is not on the bundled list). Nothing else changes, the
    AI history included. `composer.json` keeps `^0.7`; `MaintenanceCheckTest`
    reads `v0.7.1` from the lock (red on `v0.7.0`, green after). AC4's
    baseline counts stand (the release suite passes on v0.7.1's `src/`);
    only its `verifier` field moves.

21. **2026-10-23, approved by Maurice van Loon ("wordpress kan nu al"; the baseline and plugin 0.7.0: "ja goed").** The bundled verifier moves to v0.8.0, a minor: a validation time, crJSON and the conformance programme's trust lists, none of which the plugin calls, and the fixes of a review of the whole code base, two of which (an ingredient acknowledging its own failures; a redaction reaching the active manifest) apply to JPEG, PNG and WebP. `composer.json` moves to `^0.8`; `MaintenanceCheckTest` reads `v0.8.0` from the lock (red on `v0.7.1`, green after). Measured for this plugin through its own `Outcome` (every field): the verifier's 572 JPEG, PNG and WebP fixture files under the bundled settings, DigiCert on and off (1,144 runs), under 0.7.1 and 0.8.0, 0 exceptions: no entry moves, in any field. AC4's baseline grows, each finding reviewed: two `json_encode`, two `serialize` (a comparison; nothing is unserialized), two `base64_encode`, one `base64_decode` and 27 `ExceptionNotEscaped`, all in code the plugin never calls (`toCrJson()`, `fromTrustLists()`); `tests/wpcs-verifier-baseline.json` names each.

22. **2026-10-24, approved by Maurice van Loon ("akkoord, bouw stap 1 en 2").** The bundled verifier moves to v0.8.1, a patch: two ways to a wrong `Trusted` that 0.8.0 has, both for JPEG, PNG and WebP, are closed. A second ingredient assertion naming the same manifest now has its own hash checked (the verifier's SPEC-021 amendment 7), and an ingredient whose references lead back to the active manifest can no longer redact one of its assertions (SPEC-035 amendment 7); a cyclic reference is no longer acknowledged by a recorded status (SPEC-070 amendment 4). `src/` changes in four files (`Manifest/ManifestGraph.php`, `Manifest/ManifestStore.php`, `Verifier/IngredientManifestCheck.php`, `Verifier/Verifier.php`), with no new message. `composer.json` stays on `^0.8`; `MaintenanceCheckTest` reads `v0.8.1` from the lock (red on `v0.8.0`, green after). Measured through the plugin's own `Outcome` (every field but the time and the verifier version): the verifier's 581 JPEG, PNG and WebP fixture files under the bundled settings, DigiCert on and off (1,162 runs), under 0.8.0 and 0.8.1, 0 exceptions: only the five fault files of `graph-fuzz/`, `graph-fuzz-cycle/` and `graph-fuzz-cycle-acknowledged/` move, `Valid` to `Invalid`, in both modes (10 runs); their signer is a throw-away root outside the bundled lists, hence `Valid` and not `Trusted`. WPCS on the verifier's `src/` of both versions gives the same counts, so AC4's baseline stands; only its `verifier` field moves.

23. **2026-10-25, approved by Maurice van Loon ("akkoord, stop colima en doe de plugin en demo").** The bundled verifier moves to v0.8.2, a patch measured against `c2patool` 0.28.3. Two signatures that 0.8.1 called `Valid`, or `Trusted` under a trusted root, are now `Invalid` with `signingCredential.invalid`, as `c2patool` says: an ECDSA algorithm under a key on another curve (the verifier's SPEC-009 amendment 5) and a signer certificate signed with `id-Ed25519` and algorithm parameters (SPEC-015 amendment 11). And the update-manifest rules no longer judge a manifest nothing reaches (SPEC-022 amendment 8), so such a file is no longer `Invalid` where `c2patool` says `Trusted`. `src/` changes in five files (`Cose/SignatureVerifier.php`, `Manifest/UpdateManifestCheck.php`, `Trust/CertificateExtensions.php`, `Trust/CertificateProfileCheck.php`, `Verifier/Verifier.php`). `composer.json` stays on `^0.8`; `MaintenanceCheckTest` reads `v0.8.2` from the lock (red on `v0.8.1`, green after). Measured through the plugin's own `Outcome` (every field but the time and the verifier version): the verifier's 598 JPEG, PNG and WebP fixture files under the bundled settings, DigiCert on and off (1,196 runs), under 0.8.1 and 0.8.2, 0 exceptions: only six files new in the verifier since 0.8.1 move, in both modes (12 runs). `ecdsa-pairing/es256-p384`, `es384-p256`, `es512-p384` and `profile-ed25519/leaf-signature-params` go `Valid` to `Invalid` (`signingCredential.invalid`); `graph-fuzz-update/an-unreached-update-manifest-with-a-fault` and `an-unreached-standard-manifest-with-two-parents` go `Invalid` to `Valid`. Their signers are throw-away roots outside the bundled lists, hence `Valid` and not `Trusted`. WPCS on the verifier's `src/` of both versions: six more `ExceptionNotEscaped` (796 to 802), all in the one new message of `SignatureVerifier::requireFit()`, which carries the algorithm's name and number, the key's kind and curve, and a fixed curve name; the plugin keeps only failure codes and never shows a verifier message. AC4's baseline takes the new count.

24. **2026-10-26, approved by Maurice van Loon ("akkoord, ga door met de WordPress-plugin").** The bundled verifier moves to v0.8.3, a patch whose public contract is unchanged. It reads an MP4 with a Merkle tree over its `mdat` (the verifier's SPEC-080), which the plugin never checks, and follows `c2patool` in two cases that 0.8.2 called `Valid`, or `Trusted` under a trusted root: a BMFF hash with no algorithm named (SPEC-027 amendment 9; MP4 only) and a `c2pa.opened` action whose parent reference is followed by a reference to nothing or to a `componentOf` ingredient (SPEC-033 amendment 3). An ingredient's own stapled `revoked` now counts (SPEC-066 amendment 2). `src/` changes in seven files (`Cbor/CborDecoder.php`, `Container/IsobmffManifestStoreExtractor.php`, `Hash/BmffHashCheck.php`, `Manifest/ActionsCheck.php`, `Manifest/Manifest.php`, `Verifier/IngredientManifestCheck.php`, `Verifier/Verifier.php`). `composer.json` stays on `^0.8`; `MaintenanceCheckTest` reads `v0.8.3` from the lock (red on `v0.8.2`, green after). Measured through the plugin's own `Outcome` (every field but the time and the verifier version): the verifier's 623 JPEG, PNG and WebP fixture files under the bundled settings, DigiCert on and off (1,246 runs), under 0.8.2 and 0.8.3, 0 exceptions: only four files new in the verifier since 0.8.2 move, in both modes (8 runs), each `Valid` to `Invalid`: `opened-references/opened-good-component`, `opened-good-unresolvable` and `opened-unresolvable-good` (`assertion.action.ingredientMismatch`) and `ingredient-staple/child-staple-revoked` (`signingCredential.ocsp.revoked`). Their signers are throw-away roots outside the bundled lists, hence `Valid` before and not `Trusted`. WPCS on the verifier's `src/` of both versions: eight more `ExceptionNotEscaped` (802 to 810), nine new in the ISOBMFF extractor's proof-box walk (integers, and one purpose made printable by `Bytes::printableText()`) and one fewer in `BmffHashCheck`; the plugin keeps only failure codes and never shows a verifier message. AC4's baseline takes the new count.
25. **2026-11-10, approved by Maurice van Loon ("akkoord, bouw stap 1 en 2"; the measurement and the baseline: "akkoord, bouw stap 5 en keur de 8 goed").** The bundled verifier moves from v0.8.3 to v0.10.0, two minors in one step, as agreed on 2026-10-29. 0.9.0 adds the evidence behind a verdict (`trustLists()`, `evidence()`), an optional last `Verifier` constructor argument (a revocation source) and two `StatusCode` cases; 0.10.0 writes that evidence down (`evidenceToArray()`, `evidenceToJson()`) and carries the fixes of a security review of the whole code. Nothing in the public contract was removed or renamed (the verifier's CHANGELOG). The plugin calls none of the new API: it builds `new Verifier(text: …)` with a named argument and calls `verify()`, and it has no `match` over `StatusCode`, so no plugin code is expected to change (reasoned). Fixes that reach JPEG, PNG and WebP, by the CHANGELOG (reasoned, to be measured below): files that were `Trusted` and are now `Invalid` (a CAWG identity outside the active manifest or under an instance label, a Time Stamping EKU named twice, an OCSP `good` without `nextUpdate`, a delegated OCSP responder outside its validity); inputs that made `verify()` throw and now give a report, two of them relevant to WordPress in particular (a bad Ed25519 signature under sodium_compat, which WordPress loads where ext-sodium is absent; an assertion or manifest label of digits only), so where the plugin stored state `error` it now stores the verifier's verdict; and a deliberate new difference from `c2patool`: a JPEG with more than 4,096 segments before SOS, or a PNG with more than 65,536 chunks, is refused. `composer.json` moves to `^0.10`; `MaintenanceCheckTest` reads `v0.10.0` from the lock (red on `v0.8.3`, green after). Measured through the plugin's own `Outcome` (every field but the time and the verifier version): the verifier's 668 JPEG, PNG and WebP fixture files (its repository at the v0.10.0 release) under the bundled settings, DigiCert on and off (1,336 runs), under 0.8.3 and 0.10.0, 0 exceptions escaping `Checker`: 14 files move, each in both modes alike (28 runs). The six files of `numeric-label/` go from state `error` (reason `exception`) to a verdict: `numeric-label-0` and `-5` to `Valid`, the four `numeric-manifest-v1-*` to `Invalid` (`claimSignature.missing`; for the `-claim-` pair `claimSignature.mismatch`, `assertion.dataHash.mismatch`, `signingCredential.untrusted`). Three CAWG files (`cawg/cawg-ingredient`, `cawg-ingredient-instance`, `cawg-instance`) go `Valid` to `Invalid` (`general.error`, `signingCredential.untrusted`). Five `claim/assertion-cbor-*` files stay `Invalid`, their code `general.error` now `assertion.cbor.invalid` (the verifier's SPEC-088); the plugin stores the codes and shows them, and no plugin code tests for either. Every signer that moves is a throw-away or test root outside the bundled lists, so no `Trusted` verdict moves. The `error` runs fall from 22 to 10; the 10 left are the same five truncated or malformed files as before (reason `unreadable`). Not covered by this corpus (reasoned from the CHANGELOG): the sodium_compat fix, as this machine has ext-sodium, and the 4,096-segment and 65,536-chunk limits, whose probes the verifier builds in its tests rather than keeping as files. WPCS on the verifier's `src/` of both versions (without `src/Cli`, which does not ship; the 0.8.3 counts equal the old baseline exactly): four more `base64_encode` and two more `json_encode`, all in the new `Verifier/EvidenceDocument.php` behind `evidenceToArray()` and `evidenceToJson()`, which the plugin never calls; and 26 more `ExceptionNotEscaped` (810 to 836), in new refusal messages of the CBOR decoder and its budget, the JPEG segment and PNG chunk limits, `Manifest.php`, `Cose/PublicKey.php`, `Timestamp/SignedData.php`, `Timestamp/TstInfo.php` and an unreachable `LogicException` in `Trust/ChainCheck.php`. Their values are offsets, counts, limits and fixed text; the values from the file are an assertion label, a CBOR map key (shown only when printable ASCII, otherwise as hex) and a hash algorithm's OID. The plugin keeps only failure codes and never shows a verifier message. AC4's baseline takes the new counts, each finding named in its `about`. Maurice also reviewed and approved the eight `ExceptionNotEscaped` findings that amendment 24 added for v0.8.3 (the proof-box walk of the ISOBMFF extractor, MP4 only), which had been left for his review.
26. **2026-11-11, approved by Maurice van Loon ("bereid tracefern 0.8.1 voor").** The bundled verifier moves from v0.10.0 to v0.10.1, a patch. It adds one check, C2PA 2.4 §10.2.3.2: an icon that is not a hashed URI is `hashedURI.missing` and the file `Invalid`, as `c2pa` 0.91.11 reports it; and one `StatusCode` case, `HashedUriMissing`. The plugin has no `match` over `StatusCode` and stores the codes as text, so no plugin code changes (reasoned). `composer.json` stays at `^0.10`; `MaintenanceCheckTest` reads `v0.10.1` from the lock (red on `v0.10.0`, green after). Measured through the plugin's own `Outcome` (every field but the time and the verifier version): the verifier's 677 JPEG, PNG and WebP fixture files (its repository at the v0.10.1 release) under the bundled settings, DigiCert on and off (1,354 runs), under 0.10.0 and 0.10.1, 0 exceptions escaping `Checker`: 5 files move, each in both modes alike (10 runs), all `Valid` to `Invalid` with `signingCredential.untrusted` and `hashedURI.missing`: `icons/agents-icon.png` and four of the verifier's `icon-forms/` probes (`action-agent-icon-resource`, `generator-icon-resource`, `generator-icon-text`, `templates-icon-resource`). The verifier's own release note names one file, because it measured at a validation time (2026-10-27) before the probes' certificates (2026-11-10), when all eight probes were `Invalid` under both versions; at today's time the four bad-icon probes move too. No `Trusted` verdict moves; the `error` runs stay at 10, the same five unreadable files. The release suite's WPCS check finds nothing beyond AC4's baseline, which is unchanged.
27. **2026-11-13, approved by Maurice van Loon ("werk Tracefern bij naar verifier 0.11.0"; the amendment and the ten new findings: "goedgekeurd, commit en draai de release-suite").** The bundled verifier moves from v0.10.1 to v0.11.0, a minor: it verifies the general box hash in a JPEG (`c2pa.hash.boxes`, as Microsoft Bing Image Creator writes every file; its SPEC-090) where 0.10 refused it by name with `general.error`, and it reads a JUMBF URI written without the leading slash from the store's root (its SPEC-042). Five `StatusCode` cases (`assertion.boxesHash.*`); nothing in the public contract removed or renamed (the verifier's CHANGELOG). The plugin builds `new Verifier(text: …)`, calls `verify()` and has no `match` over `StatusCode`, so no plugin code changes (reasoned). `composer.json` moves to `^0.11`; `MaintenanceCheckTest` reads `v0.11.0` from the lock (red on `v0.10.1`, green after). Measured through the plugin's own `Checker` and `Outcome` (every field but the time and the verifier version), each side loading its own vendor tree (checked: `Verifier::VERSION` 0.10.1 and 0.11.0): the verifier's 700 JPEG, PNG and WebP fixture files (its repository at `7e325eb`, the v0.11.0 release commit) under the bundled settings, DigiCert on and off (1,400 runs), 0 exceptions escaping `Checker`. 23 files move, each in both modes alike (46 runs), all of them the verifier's own probes: five `box-hash/written*` and `slashless/all-slashless.png` go `Invalid` to `Valid` (their throw-away roots are not in the bundled lists); the other 13 `box-hash/` variants stay `Invalid`, their codes now naming the box hash (`assertion.boxesHash.malformed`, `.mismatch`, `.unknownBox`, or `algorithm.unsupported`) where they said `general.error` or `claimSignature.missing`; the Bing file (`writers/microsoft-20260609-bing-fast-heartbeat.jpg`) stays `Invalid`, now with `signingCredential.expired` and `signingCredential.untrusted` (its leaf expired on 2026-10-01) instead of `claimSignature.missing`; `slashless/outside-manifest.png` stays `Invalid` with `assertion.outsideManifest` for `assertion.missing`; `c2pa-rs/prerelease.jpg` stays `Invalid` with `general.error` and `assertion.hashedURI.mismatch` for `claimSignature.missing`. No `Trusted` verdict moves (4 before and after); `error` runs stay 10. A Bing file whose certificate is still valid would now get a verdict instead of `Invalid`; none is in the corpus (reasoned). WPCS on the verifier's `src/` of both versions (without `src/Cli`): 10 more `ExceptionNotEscaped` (836 to 846), all in the new `Hash/JpegBoxMap.php`. Their values are offsets, counts and limits as integers, a marker or byte as two hex digits, and a marker name from the class's own T.81 table; no text from the file. The plugin keeps only failure codes and never shows a verifier message. AC4's baseline takes the new count and `verifier` `v0.11.0`; it said `v0.10.0` through 0.10.1, whose counts stood. Unit (134), integration (287) and multisite (9) green; the release suite needs the commit, since the build packs `HEAD`.

28. **2026-11-23, approved by Maurice van Loon ("werk de WordPress-plugin bij naar 0.11.5"; the plan: "ja akkoord"; the amendment and the new finding: "goedgekeurd, commit en draai de release-suite").** The bundled verifier moves from v0.11.0 to v0.11.5, five patches. `composer.json` stays on `^0.11`. In the verifier's CHANGELOG:
   - 0.11.1 and 0.11.3 change crJSON only, which the plugin does not use;
   - 0.11.2 refuses a validation time RFC 3339 cannot write, and the plugin passes none;
   - 0.11.4 treats a timestamp authority whose certificate fails the certificate profile as an untrusted time-stamp, ignored, instead of making the file `Invalid` (its SPEC-017 amendment 12);
   - 0.11.5 changes only which status codes stand beside a refused or expired credential, and no verdict.

   Nothing in the public contract is removed or renamed (217 symbols). The plugin reads one code by name: `Outcome::onlyUnknownSigner()` asks whether an ingredient's failures are `signingCredential.untrusted` alone. 0.11.5 adds `untrusted` only beside `signingCredential.expired`, so such a list was never "untrusted alone" and still is not. No plugin code changes (reasoned).

   `MaintenanceCheckTest` reads `v0.11.5` from the lock: red on `v0.11.0`, green after.

   **Measured** through the plugin's own `Checker` and `Outcome`, comparing every field but the time and the verifier version:
   - Each side loaded its own copied vendor tree, checked: `Verifier::VERSION` 0.11.0 and 0.11.5, and each loading its own `src/`.
   - The verifier's 702 JPEG, PNG and WebP fixture files (its repository at `88a1202`), under the bundled settings with DigiCert on and off: 1,404 runs, 0 exceptions escaping `Checker`.
   - 11 files move, each in both modes alike (22 runs), all of them the verifier's own timestamp probes. They go `Invalid` to `Valid` (their throw-away roots are not in the bundled lists): the eight `timestamp/tsa-matrix/tsa-leaf-*` probes and `timestamp/tsa-profile/tsa-leaf-ca-true`, `-no-key-usage`, `-sha1`.
   - `timestamp/tsa-profile/expired-signer-tsa-leaf-ca-true` and `…-eku-email-only` stay `Invalid` and lose `signingCredential.invalid` from their codes (4 runs).
   - No other field moves. No `Trusted` verdict moves (4 before and after), and `error` runs stay 10.
   - The status codes that 0.11.5 withholds are success codes, and the plugin keeps only failure codes. The `untrusted` it adds stands only beside a chain the bundled lists trust, which none of these probes has. So 0.11.5 itself moves nothing here.

   **WPCS**, with the plugin's sniffs, on the verifier's `src/` of both versions (without `src/Cli`): one more `ExceptionNotEscaped` (846 to 847), in `Verifier/Verifier.php`. It is the `InvalidArgumentException` of 0.11.2 for a validation time outside the years 0001–9999. Its message holds a fixed text and the caller's own time, formatted by `gmdate()`: nothing from the file. The plugin passes no validation time, keeps only failure codes and never shows a verifier message. AC4's baseline takes the new count and `verifier` `v0.11.5`. The other six counts stand.

   Unit (134), integration (287) and multisite (9) green. The release suite packs `HEAD`, so it needs the commit.

29. **2026-12-07, approved by Maurice van Loon ("akkoord, keur beide amendementen en de 17 meldingen goed").** The bundled verifier moves from v0.11.5 to v0.12.1, a minor and a patch. `composer.json` moves to `^0.12`. In the verifier's CHANGELOG:
   - 0.12.0 adds ML-DSA claim signatures (C2PA 2.5 §12.3.1), **off by default** because `c2patool` does not verify them yet; `new Verifier(mlDsa: true)` turns them on. It also closes a way around the verifier's one-box rule for data boxes (its SPEC-067 amendment 2): a second box under the icon's label with an unknown type UUID now makes the file `Invalid`.
   - 0.12.1 follows three C2PA 2.5 rules as `c2patool` 0.29.0 reads them: a plain text with more than one wrapper, or none valid, has no manifest (§14.5.2.6; see SPEC-036 amendment 2); the same chain under label 33 and `"x5chain"` is one credential (§13.2, §13.5); a zero-filled redaction placeholder is read as a redaction (§14.10.3).

   The public contract grows from 217 to 218 symbols (`FragmentedVerifier::__construct`) and `Verifier` takes a new optional argument; nothing is removed or renamed. The plugin builds `new Verifier` or `new Verifier(text: …)` with a named argument, so ML-DSA stays off: the plugin's verdict keeps matching the verifier's command line with its defaults and `c2patool`. Turning it on would need its own spec. No plugin code changes (reasoned).

   `MaintenanceCheckTest` reads `v0.12.1` from the lock: red on `v0.11.5`, green after.

   **Measured** through the plugin's own `Checker` and `Outcome`, comparing every field but the time and the verifier version:
   - Each side loaded its own copied vendor tree, checked: `Verifier::VERSION` 0.11.5 and 0.12.1; the lock differs only in `provemark/c2pa-verifier`.
   - Every fixture of the verifier (its repository at `7ae592d`, the v0.12.1 release) whose extension the plugin checks (JPEG, PNG, GIF, WebP, WAV, MP3, FLAC, and TXT with the text reader on): 915 files, under the bundled settings with DigiCert on and off: 1,830 runs, 0 exceptions escaping `Checker`.
   - 9 files move, each in both modes alike (18 runs), all of them the verifier's own probes:
     - `databox/databox-twin-unknown-uuid.png`: `Valid` to `Invalid` (`assertion.missing`).
     - `redaction-uuid/zeroed.png` and `chain-constraints/x5chain-same-unprotected.png`: `Invalid` to `Valid`.
     - `text/two-wrappers.txt`, `version-2.txt`, `cut-in-store.txt`, `letter-in-run.txt`: `Invalid` to `none`.
     - `text/bad-then-good.txt` stays `Invalid`, now with `assertion.dataHash.mismatch` and `signingCredential.untrusted` and a signer, where it had `manifest.text.corruptedWrapper`.
     - `cose/double-label.png` stays `Invalid`, now with `signingCredential.invalid` and no signer, where it had `claimSignature.mismatch` and `signingCredential.untrusted`.
   - The throw-away roots of the files that move are not in the bundled lists, so they are `Valid`, not `Trusted`. No `Trusted` verdict moves (4 before and after); `error` runs stay 38. The seven `ml-dsa/` probes do not move.
   - In the plugin's own tests one assertion depends on a moved file: `TextTest` AC4 (`text-two-wrappers.txt`, SPEC-036 amendment 2).

   **WPCS**, with the plugin's sniffs, on the verifier's `src/` of both versions (without `src/Cli`; the 0.11.5 counts equal the baseline exactly):
   - 15 more `ExceptionNotEscaped` (847 to 862): +13 in `Cose/SignatureVerifier.php` (the ML-DSA refusals: the algorithm number, its name from the class's own `NAMES` table, `PublicKey::describe()`), +9 in `Cose/PublicKey.php` (reading an ML-DSA key: the parameter set and lengths as integers, fixed text, and the inner ASN.1 parser's message), +2 in `Cose/CoseSign1.php` (fixed texts about two chains), and 9 fewer in `Container/PlainTextManifestStoreExtractor.php` (the refusals that are now "no manifest").
   - One more `base64_encode`, in `Cose/PublicKey.php` (an ML-DSA public key built as PEM), and one more `base64_decode`, in the new `Cose/MlDsa.php` (a fixed self-test signature in the class's own constant).
   - Nothing from the file reaches these messages except what the ASN.1 parser already reported before. The plugin keeps only failure codes and never shows a verifier message. AC4's baseline takes the new counts and `verifier` `v0.12.1`; Maurice reviewed and approved the 17 findings.

30. **2026-12-16, approved by Maurice van Loon ("ja").** The bundled verifier moves from v0.12.1 to v0.13.1, a minor and a patch. `composer.json` moves to `^0.13`. In the verifier's CHANGELOG:
   - 0.13.1 reads the multi-asset hash (C2PA 2.4 §15.12.4; its SPEC-094). A file can be several files in a row, such as a Pixel photo with its gain map. When the hash over the whole file fails, the signer's list of parts now decides: a file from which only a part marked optional was removed goes from `Invalid` to `Valid` or `Trusted`, as in `c2patool` 0.29.1.
   - 0.13.1 closes two ways to a wrong `Trusted`, both needing a trusted key: under an update manifest, an older manifest's data hash answered for a box, BMFF or second data hash that did not match; and a box hash listed only in `gathered_assertions` counted as a hard binding.
   - 0.13.0 reads TIFF. The plugin does not check TIFF uploads and that stays so (`UploadHook::MIME_TYPES`); checking them would need its own spec.

   The report's `format` has a new value, `tiff`, `StatusCode` has four new cases and `Verifier` takes new optional arguments. The plugin passes `format` and codes on as text, matches neither exhaustively, and builds `new Verifier` or `new Verifier(text: …)` with a named argument, so no plugin code changes (reasoned). The plugin does not say that an optional part is missing: the verifier says it only in an explanation, which the plugin does not keep.

   `MaintenanceCheckTest` reads `v0.13.1` from the lock: red on `v0.12.1`, green after.

   **Measured** through the plugin's own `Checker` and `Outcome`, comparing every field but the time and the verifier version:
   - Each side loaded its own exported verifier tree; `Verifier::VERSION` was 0.12.1 and 0.13.1.
   - Every fixture of the verifier (its repository at `4ac0856`, the v0.13.1 release) whose extension the plugin checks, TXT with the text reader on: 986 files, under the bundled settings with DigiCert on and off: 1,972 runs, 0 exceptions escaping `Checker`.
   - 54 files move, each in both modes (108 runs), all of them the verifier's own probes in `binding-kind/` and `multi-asset/`:
     - 8 go from `Invalid` to `Valid`: `binding-kind/box-match-updated.jpg`, `list-fragments.jpg`, `list-one-file.jpg`; `multi-asset/image-in-two.jpg`, `optional-missing.jpg`, `parts-64.jpg`, `png-optional-missing.png`, `reference-relative.jpg`.
     - 4 go from `Valid` to `Invalid`: `binding-kind/bmff-mismatch-updated.jpg`, `box-gathered.jpg`, `box-mismatch-updated.jpg`, `instance-mismatch-updated.jpg`.
     - 42 in `multi-asset/` stay `Invalid` with another code (`assertion.multiAssetHash.malformed`, `.mismatch` or `.missingPart`).
   - No `Trusted` verdict moves (4 runs before and after); `error` runs stay 38.
   - The plugin's own 33 fixture files with such an extension: none moves.
   - 28 TIFF fixtures renamed to `.jpg`: `error` (`unsupported`) under 0.12.1; under 0.13.1 they get a verdict, `none` or `unreadable`.

   **WPCS**, with the plugin's sniffs, on the verifier's `src/` of both versions (without `src/Cli`; the 0.12.1 counts equal the baseline exactly): 82 more `ExceptionNotEscaped` (862 to 944), nothing else.
   - 45 in the new `Container/TiffManifestStoreExtractor.php`: offsets, counts and limits as integers, bytes as hex, fixed text.
   - 34 in the new `Hash/MultiAssetHashCheck.php`: part numbers, offsets and lengths as integers, a status code, fixed text, an assertion label or URI from the file, and the explanation of another check.
   - 3 in `Manifest/Manifest.php`: the refusal of a URI of more than 32 boxes (the URI from the file, cut to 200 bytes).
   - The plugin keeps only failure codes and never shows a verifier message. AC4's baseline takes the new count and `verifier` `v0.13.1`; Maurice approved the 82 findings.

## Traceability

| Acceptance criterion | Test (file :: name / group) | Source (file/symbol) |
|----------------------|-----------------------------|----------------------|
| AC1 | `tests/Release/ReleaseTest.php` :: AC1 | `.gitattributes`, `tools/build.sh` |
| AC2 | `tests/Release/ReleaseTest.php` :: AC2 | the built zip; `.wp-env.release.json` |
| AC3 | `tests/Release/ReleaseTest.php` :: AC3 | the built zip (Plugin Check 2.1.0, nothing excluded) |
| AC4 | `tests/Release/ReleaseTest.php` :: AC4 | `tests/wpcs-verifier-baseline.json`; `wpcsFindings()`, `beyondBaseline()` in `tests/Pest.php` |
| AC5 | `tests/Release/ReleaseTest.php` :: AC5 | `provemark-c2pa-check.php` (the missing-vendor notice) |
| Screenshots | — (made by hand in Chrome on the clean environment) | `docs/screenshots/`, `README.md` |
