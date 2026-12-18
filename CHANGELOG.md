# Changelog

## [1.0.6] - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196, CVE-2026-144291), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- Refresh published Stackline aliases and the development dependency closure.
- Check package and documentation versions against the release manifest.
- The frozen development-only comparison fixtures (`source-map-resolve` 0.5.3 and 0.6.0) keep their CommonJS `decode-uri-component` 0.2.2 (CVE-2026-118664, CVE-2026-45822): the fixed 0.5.x line is ESM-only and cannot load in those oracles. Production installs have no dependencies and the published package excludes the fixtures; the renewed exception is documented in DEPENDENCY_DECISIONS.md.
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 2 vulnerabilities (previously 10).

## [1.0.3] - 2026-09-29

- Use verified Stackline forks of path-browserify, url, and setimmediate through exact npm aliases, preserving imports and the Node 12 API.
- Keep the frozen upstream comparison fixtures unchanged and explicitly report their existing development-only decoder advisory.
- Publish the tested CI archive with provenance and an immutable release; include actual browser bundle materials in the release SBOM.

## [1.0.2] - 2026-09-28

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Update the development-only qs parser to 6.16.0; preserve the existing runtime dependency contract.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.1 - 2026-08-30

- Remove both production dependency edges while preserving Node 12, CommonJS,
  ESM, browser, URL-decoding, and UTF-8 base64 behavior.
- Replace the abandoned `atob@2.1.2` package with the runtime's native base64
  primitive and maintain the tolerant URI decoder in-tree under its MIT terms.
- Require warning-free packed installs, a valid dependency tree, and zero
  production audit findings.

## 1.0.0 - 2026-08-27

- Preserve the seven-function `source-map-resolve@0.6.0` CommonJS API.
- Preserve callback/sync readers, partial error metadata, embedded/external
  maps, source contents, source-root options, direct-map mode, and XSSI parsing.
- Add differential coverage for the shared ordinary `0.5.3` surface used by
  active direct consumers.
- Correct Windows drive-letter loss without changing POSIX or network URLs.
- Exact-pin the two then-audited patched runtime dependencies.
- Add ESM, TypeScript 3.9/current declarations, and tested browser artifacts.
- Add packed-consumer, dependency/license, artifact inventory, checksum, and
  CycloneDX SBOM support.
