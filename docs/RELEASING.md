# Releasing copilotline

`copilotline` publishes to npm with **OIDC trusted publishing** — there is
**no `NPM_TOKEN`** to create, store, or rotate. Each publish authenticates with a
short-lived, workflow-scoped credential minted by GitHub Actions' OIDC. The
pipeline mirrors the hardened `arcasilesgroup/ai-engineering` release pattern.

## Security properties

| Control | How |
|---|---|
| No long-lived secret | OIDC trusted publishing — nothing to leak or expire |
| Supply-chain pinning | every action pinned to a full commit SHA |
| Least privilege | `contents: read` by default; `id-token`/`attestations`/`contents: write` granted per job |
| Build once | one `build` job packs the tarball; `publish-npm` ships that exact artifact |
| Provenance | npm registry provenance (auto via OIDC) for the package; GitHub build-provenance attestations for the binaries |
| No concurrent releases | `concurrency` group keyed on the tag |
| Gated publish | the `npm` GitHub Environment carries deployment protection rules |

## Moving from `@arcasilesgroup/copilotline`

Public Arcasiles packages live on npmjs.com under the `@arcasiles` scope;
`@arcasilesgroup` is reserved for private packages on GitHub Packages. The
package was therefore renamed from `@arcasilesgroup/copilotline` to
`@arcasiles/copilotline`. The binary, the GitHub repository, and the release
tags are unchanged — only the npm name moved.

One-time, in order:

1. **Publish the first version of the new name** from a machine with an
   interactive login. npm refuses to attach a trusted publisher to a package
   that does not exist yet, so this one publish cannot come from CI:

   ```bash
   npm login            # browser + 2FA; writes an auth token to ~/.npmrc
   npm publish --access public
   npm logout           # drop the token from ~/.npmrc once the publish is done
   ```

   `npm login` persists a registry token in `~/.npmrc`. If you skip
   `npm logout`, delete the `//registry.npmjs.org/:_authToken=` line yourself —
   a stale token on disk is exactly what trusted publishing exists to retire.

2. **Configure the trusted publisher** for `@arcasiles/copilotline` within 2
   days, at `https://www.npmjs.com/package/@arcasiles/copilotline/access`:
   GitHub Actions, organization/user `arcasilesgroup`, repository
   `copilotline`, workflow filename `release.yml`, environment `npm`.

3. **Run the release workflow** (*Cutting a release* below) so the next
   version ships through OIDC with provenance, proving the trusted publisher
   works.

4. **Require 2FA for publishes** on the new package:

   ```bash
   npm access set mfa=publish @arcasiles/copilotline
   ```

5. **Deprecate the old name** so existing installs get a pointer to the new
   one instead of silently drifting:

   ```bash
   npm deprecate @arcasilesgroup/copilotline "Moved to @arcasiles/copilotline: npm uninstall -g @arcasilesgroup/copilotline && npm install -g @arcasiles/copilotline"
   ```

Switching an existing install:

```bash
npm uninstall -g @arcasilesgroup/copilotline
npm install -g @arcasiles/copilotline
```

## One-time setup

### 1. Bootstrap the package (first publish only)

npm requires a package to **exist** before a trusted publisher can be attached
(the chicken-and-egg problem). Publish the very first version from a trusted
machine using an interactive login — **not** a stored token:

```bash
cd copilotline
npm login            # browser + 2FA; writes an auth token to ~/.npmrc
bun run build        # produce dist/cli.js
npm publish --access public
npm logout           # drop the token from ~/.npmrc once the publish is done
```

This creates `@arcasiles/copilotline` on npm. `npm login` persists a token in
`~/.npmrc`; `npm logout` (or deleting the `//registry.npmjs.org/:_authToken=`
line) removes it. Every release afterwards is fully automated and tokenless.

### 2. Configure the trusted publisher on npmjs.com

1. Open `https://www.npmjs.com/package/@arcasiles/copilotline/access`.
2. Under **Trusted Publisher**, choose **GitHub Actions** and set:
   - Organization / user: `arcasilesgroup`
   - Repository: `copilotline`
   - Workflow filename: `release.yml`
   - Environment: `npm`
3. Save.

### 3. Create the `npm` GitHub Environment

Repo **Settings → Environments → New environment → `npm`**. Optionally add
required reviewers or restrict it to release tags. The `publish-npm` job targets
this environment, so its protection rules gate every publish.

## Cutting a release

1. Bump `version` in `package.json` (the `VERSION` constant is sourced from it).
2. Move the `[Unreleased]` CHANGELOG section under the new `[x.y.z]` heading.
3. Merge to `main`.
4. Publish a GitHub Release with tag `vX.Y.Z` (must equal `package.json`).

The release event triggers `release.yml`:

- **build** — tests, typecheck, bundle, `npm pack`, SHA256, upload artifact.
- **publish-npm** — OIDC publish of the packed tarball (provenance automatic).
- **binaries** — cross-compiled binaries (darwin/linux/windows), each with a
  build-provenance attestation and a `.sha256`, uploaded to the Release.

### Recovery / re-publish

Use **Run workflow** (`workflow_dispatch`) on the Release workflow and pass the
tag (e.g. `v0.2.0`) to re-run a release without re-cutting the GitHub Release.

## Verifying a published release

```bash
npm view @arcasiles/copilotline version
npm view @arcasiles/copilotline dist.attestations   # provenance present
gh attestation verify copilotline-linux-x64 --repo arcasilesgroup/copilotline
```
