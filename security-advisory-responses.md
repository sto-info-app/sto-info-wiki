# Security Advisory Responses

This page records how STO Info responded to external security advisories that affected more than one repository. It is an overview: the canonical, versioned detail lives in each repository's `/docs` and `SECURITY.md`, linked below.

---

## December 2026: minimatch, glob, cross-spawn and terser advisories

### What happened

- **minimatch** ([GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w), low, published 4 December 2026): a crafted pattern could bypass the weighting in minimatch's shared matcher cache. Releases 11.0.6 to 11.0.9 are affected; 11.0.10 fixes it. The NestJS CLI pins 11.0.9 exactly.
- **glob** ([GHSA-c6wh-w8c3-cv3g](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g), moderate, published 4 December 2026): an absolute `ignore` pattern was silently skipped when the search path contained braces. Every release up to 14.0.5 is affected, the same fixed line as the two earlier glob advisories.
- **cross-spawn** ([GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) critical, [GHSA-m6qr-m48x-3xhh](https://github.com/advisories/GHSA-m6qr-m48x-3xhh) and [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f) high, published 1 to 4 December 2026): command and argument injection when spawning processes on Windows.
- **terser** ([GHSA-6jpm-p5cq-9q44](https://github.com/advisories/GHSA-6jpm-p5cq-9q44), moderate, published 1 December 2026): source code from an input source map could leak into the output.

None of these libraries is given untrusted input anywhere in STO Info, and the services run on Linux, where the cross-spawn flaws do not apply. The response was preventive.

---

### What changed

| Area | Change |
| --- | --- |
| Overrides | The backend, frontend, file scan worker and Shortcut bot each raised their `minimatch` override to 11.0.10 or later, covering every release from 7.0.0 to 11.0.9. Every copy now resolves to 11.0.12 (11.0.10 in the frontend). The worker and bot also widened their `glob` override to match the backend and frontend, so it covers every release up to 14.0.5. |
| Production exposure | In the backend, the mailer module's `glob` shared the NestJS CLI's `minimatch` 11.0.9, so GitHub reported that alert against production. In the Shortcut bot, TypeORM's `glob` carried `minimatch` 11.0.8. Everything else was development tooling. |
| cross-spawn and terser | Only the Shortcut bot was affected, in its development tooling. Its packages already allowed the fixed releases, so refreshing the lock file moved `cross-spawn` from 7.0.6 to 7.1.2 and `terser` from 5.46.0 to 5.51.4 without an override. The other repositories were already on `cross-spawn` 7.1.2. |
| Dependencies | All four Node.js repositories took their latest minor and patch releases, which cover every open Dependabot pull request. Every override was re-tested by removing it and is still needed. |
| Pipelines | All four Node.js repositories moved to `actions/setup-node` 7.2.0, still pinned by commit. This includes the frontend's shared setup action and the bot's pipeline, which Dependabot's pull requests did not cover. |
| Audit state | `npm audit` reports no advisories at any severity in any repository, production or development. |

The catalogue extractor and the Playwright recording project had no alerts and needed no change.

---

## November 2026: Node.js 24.22.3 security release

### What happened

- **Node.js security release**: Node.js 24.22.3, released on 10 November 2026, fixes nine high-severity TLS and HTTP/2 vulnerabilities, among them a remotely reachable TLS server crash and TLS resumption or renegotiation changing the server name (SNI), plus several medium and low ones.
- **deepmerge advisory withdrawn**: GitHub withdrew [GHSA-gcqx-w48m-w2h4](https://github.com/advisories/GHSA-gcqx-w48m-w2h4) on 16 November 2026. It was the one low-severity advisory left in development tooling after the glob and minimatch response below.

---

### What changed

| Area | Change |
| --- | --- |
| Node.js runtime | Every Node.js repository moved from 24.22.1 to **Node.js 24.22.3** for development, CI and Render, pinned in `.nvmrc`. The file scan worker's image moved to the matching `node:24.22.3-bookworm-slim` base. |
| Pipelines | The backend, frontend and file scan worker took the latest CodeQL, SonarQube scan, dependency review, OpenSSF Scorecard and cache actions, still pinned by commit. |
| Dependencies | All four Node.js repositories took their latest minor and patch releases. Every override was re-tested by removing it and is still needed. |
| Audit state | `npm audit` reports no advisories at any severity in any repository, production or development. |

The catalogue extractor has no runtime dependencies and uses floating action tags, so it needed no change.

---

## November 2026: glob and minimatch advisories

### What happened

- **glob** ([GHSA-3g3m-2fjr-6pw4](https://github.com/advisories/GHSA-3g3m-2fjr-6pw4), moderate): cancelling a file search did not stop it, so it could keep reading the filesystem after a timeout. Every release from 9.0.0 to 14.0.1 is affected.
- **minimatch** ([GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249), moderate): a crafted pattern could make matching very slow. Every release from 7.0.0 to 11.0.0 is affected.

Both were published on 30 October 2026 and fixed only in the newest major version, so the packages that depend on older versions could not pick up the fix themselves. Neither library is given untrusted input anywhere in STO Info. The response was preventive.

---

### What changed

| Area | Change |
| --- | --- |
| Overrides | The backend, frontend, file scan worker and Shortcut bot each force the affected `glob` versions to 14.0.6 or later. The first three also force the affected `minimatch` versions to 11.0.8 or later; in the bot the patched `glob` brings a patched `minimatch` with it. The overrides apply only to the vulnerable versions and stop matching once upstream packages catch up. |
| Production exposure | `glob` was in the production dependencies of the backend (through the mailer module) and the Shortcut bot (through TypeORM). Everything else was development tooling. |
| Overrides removed | Five older overrides were no longer needed and were removed: `multer` (backend and bot), `compression` and `vite` (frontend), and `argparse` (frontend and worker), whose advisory was withdrawn. |
| Dependencies | All four Node.js repositories took their latest minor and patch releases, and the pipelines took the latest CodeQL, SonarQube scan and release actions. |
| Remaining advisory | `npm audit` reported one low-severity advisory in development tooling only: `deepmerge` ([GHSA-gcqx-w48m-w2h4](https://github.com/advisories/GHSA-gcqx-w48m-w2h4)), which has no fixed release. It was withdrawn on 16 November 2026. Production dependencies were clean at every severity. |

The catalogue extractor has no runtime dependencies and its development tools were already current.

The per-repository detail is in the documents listed under [Where the detail lives](#where-the-detail-lives) below.

---

## October 2026: eMudhra certificate compromise and Node.js security release

### What happened

- **eMudhra (emSign) certificate compromise**: the private keys of eight intermediate certificates issued by eMudhra, a widely trusted certificate authority, were confirmed compromised. Software that still trusted them could be shown forged HTTPS certificates.
- **Node.js security release**: Node.js shipped 22.23.4, 24.22.1 and 26.12.1, fixing TLS hostname-check and Brotli decompression flaws and distrusting the affected certificates.
- **Sonar advisory**: SonarSource asked users of SonarQube and its scanners to update or apply a workaround for the same certificate issue.

STO Info had no indication of exploitation. The response was preventive.

---

### What changed

| Area | Change |
| --- | --- |
| Node.js runtime | Every Node.js repository moved to **Node.js 24.22.1** for development, CI and Render, pinned in `.nvmrc`. The Shortcut bot gained a pinned version for the first time. |
| File scan worker image | Rebuilt on the Node.js 24.22.1 base image with a current certificate store, verified to reject the compromised chains. |
| Code quality scanning | The SonarQube scan action moved to v8.4.0 in the backend, frontend and worker pipelines. |
| Dependencies | All repositories took their latest minor and patch releases. Overrides were refreshed, and `npm audit` is clean at every severity in all four Node.js repositories. |
| Frontend performance audit | Lighthouse CI, which pinned an outdated Lighthouse with an unpatched dependency, was replaced by a script that runs Lighthouse 13 directly. |
| Frontend icons | Font Awesome is now bundled with the site rather than loaded from a third-party script on every page. This also fixed a layout shift and a forced reflow that the new audit found. |
| TypeScript | All repositories stay on TypeScript 6 because the build tooling does not yet support TypeScript 7. The code was made ready for 7, and Dependabot no longer proposes TypeScript major updates. |

The catalogue extractor, which is Python, uses the operating system's certificate store and needed no change. This wiki has no runtime.

---

### Where the detail lives

- Backend: [SECURITY.md](https://github.com/sto-info-app/sto-info-backend/blob/development/SECURITY.md) and [docs/security.md](https://github.com/sto-info-app/sto-info-backend/blob/development/docs/security.md)
- File scan worker: [SECURITY.md](https://github.com/sto-info-app/sto-info-file-scan-worker/blob/development/SECURITY.md) and [docs/infrastructure.md](https://github.com/sto-info-app/sto-info-file-scan-worker/blob/development/docs/infrastructure.md)
- Frontend: [SECURITY.md](https://github.com/sto-info-app/sto-info-frontend/blob/development/SECURITY.md), [docs/security.md](https://github.com/sto-info-app/sto-info-frontend/blob/development/docs/security.md) and [docs/github/QUALITY-AUTOMATION.md](https://github.com/sto-info-app/sto-info-frontend/blob/development/docs/github/QUALITY-AUTOMATION.md)
- Shortcut bot: [docs/DEPENDENCIES.md](https://github.com/sto-info-app/sto-info-shortcut-bot/blob/development/docs/DEPENDENCIES.md)

---

## Related pages

- [Security and Governance Principles](security-and-governance-principles.md)
- [Repository Index](repository-index.md)
