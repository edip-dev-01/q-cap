# Security audit and hardening — 2026-12-05

Baseline: upstream `fdc31cecef5b4ef48a80acd6a3c7131d58ab5d23`. This branch is independent of the documentation-review branch. This is a targeted source/dependency/container audit, not certification that all vulnerabilities have been eliminated.

## Findings addressed

- **Unbounded archive extraction:** CLI readers previously loaded payloads and metadata without application-level resource budgets. Added 512 MiB compressed archive, 64 MiB per expanded entry, 1 MiB manifest/signature, 2 GiB total expansion, and 10,000-entry limits. Actual payload reads are bounded as well as declared sizes. Reject unsupported schema/encryption profiles, unsafe/ambiguous paths, duplicate normalized names, out-of-layout entries and ZIP symlinks.
- **Export into existing filesystem trees:** Previously exports could overwrite existing files or follow pre-existing links. `open` now requires a new destination, snapshots input bytes, stages output in a private sibling directory, and publishes only after success. Individual writes use create-new semantics, rejecting filename aliases instead of overwriting. The destination parent must still be trusted; this is not protection against a compromised host or an attacker concurrently replacing ancestor directories.
- **Ambiguous capability caveats:** Reject delimiter injection at CLI issuance and require exactly `read;path=<nonempty>;aud=<16 hex characters>` when opening. Duplicate, missing, unknown, reordered or injected caveats fail closed. This narrows previously permissive reader behavior without changing valid writer output or signed-byte encoding.
- **Slow HTTP clients:** Registry now has 10-second header, five-minute request/response and 60-second idle deadlines, with a 1 MiB header budget. This bounds connection occupation but does not replace rate limits, ingress protection or concurrency quotas.
- **Runtime base image:** Updated the Alpine 3.24 digest to the live official multi-architecture index `f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf` (3.24.4). This is a candidate remediation for the three HIGH musl/musl-utils/zlib findings in upstream run 46454165604; final image scanning is required before claiming those findings cleared. The unrelated Dockerfile edit in the original checkout was preserved.

## Compatibility

No package or archive-schema version bump. Existing valid plain/sealed profiles remain supported. Oversized archives, noncanonical capability caveats, existing export destinations and formerly tolerated ambiguous entry layouts now fail. Producers should respect reader budgets; the writer is not a streaming large-dataset implementation. Registry legacy seed acceptance remains unchanged.

## Regression checks

Added tests for oversized metadata, unsafe/out-of-layout paths, file/directory collisions, existing-file preservation, canonical capability caveats, server deadlines, repeated export rejection, failure without published output, and Unix symlink-output rejection. Existing crypto/keyfile/issuer/revocation/GeoPackage and registry upload/auth tests are retained. Unix-only tests require Linux CI.

Local validation passed: 29 Rust tests, Rust formatting, Go tests/vet, TypeScript clean install/build, CLI-to-registry artifact/revocation round trips, and diff whitespace checks. The fixed-port demo was inspected but not run locally because it terminates port-8080 listeners; CI runs it in isolation. No local race or container result is claimed.

## Follow-up image findings

Fork security run [47573503765](https://github.com/edip-dev-01/q-cap/actions/runs/47573503765) at `8534cc1` passed the repository scan and all four CodeQL lanes; the exact branch alert query returned no open alerts. CI run [47573488613](https://github.com/edip-dev-01/q-cap/actions/runs/47573488613) passed, including Linux Rust/race tests, the isolated Windows demo/integration and deployment checks.

The new image no longer reported the earlier musl/zlib findings, but reported seven HIGH package findings in BusyBox/OpenSSL (CVE-2026-140044, CVE-2026-107494 and CVE-2026-124709). The base digest alone was therefore insufficient. The runtime build now applies `apk upgrade --no-cache` against the pinned Alpine release repositories before adding certificates. This intentionally refreshes security packages at build time; the final built digest and SBOM, not just the base digest, identify deployed contents. The final image scan must still pass; no findings were suppressed.

## 2026-12-24 refresh

Fresh fork run [51685070502](https://github.com/edip-dev-01/q-cap/actions/runs/51685070502) at `f38d958` passed repository scanning and all CodeQL language jobs, but the image scan reported five HIGH Go standard-library findings: CVE-2026-97044, CVE-2026-97048, CVE-2026-97049, CVE-2026-97050 and CVE-2026-97053. The static registry binary still embedded Go 1.27.3; updating Alpine packages cannot update that runtime.

Updated the builder to Go 1.27.5, pinned its official multi-architecture digest `73ccbb50bd7aee45389a12248d61e76f144a841429551fd6208201b535b09868`, and aligned both Go CI jobs and current toolchain documentation. The official Go release history records the 2026-12-08 security release. No advisory was suppressed. Go tests and vet passed locally with `GOTOOLCHAIN=go1.27.5`; Rust tests/formatting and TypeScript clean install/build also passed. Local actionlint is unavailable. A new exact-head image scan is required before calling these findings cleared.

## Residual risks and audit limits

- One package content key means path capabilities govern compliant CLI export, not cryptographic per-file least privilege.
- Revocation is opt-in with no freshness/rollback proof. OIDC/PATs do not implement reader authorization, tenants, namespace ownership, immutable uploads, or operational audit logging.
- Registry validates signature/root-field binding but does not recompute payload Merkle roots; consumers must verify.
- Exact-byte manifest signing and delimiter token encodings remain prototype formats; no external signer identity is established by an embedded key alone.
- Local keyfiles still need strong passphrases, protected backups and trusted hosts. Key rotation/migration and KMS/HSM remain open.
- Per-entry budget does not provide global process memory/concurrency quotas. ZIP central-directory parsing occurs inside the library; compressed input is bounded.
- No production OIDC deployment, penetration test, fuzz campaign, independent cryptographic review, or proof of release publication was performed.
- Docker Desktop engine was unavailable locally. The checksum-verified Trivy 0.77.0 Windows binary was blocked by application-control policy; no attempt was made to bypass it. Fresh image/repository scans and Linux race/symlink checks must be established through the fork workflow. Workflow success must be distinguished from zero open CodeQL alerts at the exact ref.
