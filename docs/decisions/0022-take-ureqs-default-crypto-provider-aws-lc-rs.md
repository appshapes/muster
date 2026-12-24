# 0022. Take ureq's default crypto provider, aws-lc-rs, in place of ring

- **Status:** Accepted
- **Date:** 2026-12-24
- **Invariants affected:** 5, 6; no command, output field, exit code, flag or key
  source changes
- **Supersedes:** ADR 0002, in part: the crypto provider under its `rustls`, which ADR
  0002 took from `ureq`'s default without naming it, and which was `ring` up to `ureq`
  3.5. The rest of ADR 0002 stands: `ureq` 3, blocking, with `rustls` and the bundled
  roots, and four direct dependencies. ADR 0002's Status now links here.

## Context

`rustls`, the TLS library under `ureq`, does no cryptography of its own. A crypto
provider does it, chosen by a Cargo feature: `ring` or `aws-lc-rs`. ADR 0002 chose
`ureq` 3 with its `rustls` feature. Up to `ureq` 3.5.2 that feature brought `ring`:
`rustls = ["rustls-no-provider", "_ring", "rustls-webpki-roots"]`. In `ureq` 3.6.0 the
same feature brings `aws-lc-rs`: `rustls = ["rustls-no-provider", "_aws-lc-rs",
"rustls-webpki-roots"]`. Its changelog gives the reason: "Default to aws-lc-rs for
rustls for hybrid post-quantum (PQC) key exchange" (ureq #1248). `rustls` 0.23.49 has
`aws_lc_rs` among its own default features too.

Dependabot's pull request #39 moves `ureq` from 3.5.2 to 3.6.0, with `serde` and
`serde_json`. Its commit changes only `Cargo.lock`. But the lock grows from 70
packages to 78, and `rustls` depends on `aws-lc-rs` in place of `ring`. `aws-lc-sys`,
one of the new crates, compiles AWS-LC, a crypto library in C and assembly, in its
build script. So the crypto code in the binary that holds the Linear key changes.
`.claude/rules/docs.md`
requires an ADR for a change to a dependency, and `.github/dependabot.yml` expects a
cargo bump to move versions and nothing else.

`ureq` 3.6.0 has no feature that selects `ring`. To keep `ring`, muster would have to
turn on `ureq`'s `rustls-no-provider` feature, which `ureq` lists under "UNSTABLE
FEATURES. Might be removed or changed in a minor version". It would also need `rustls`
as a fifth direct dependency, with its `ring` feature, and code that gives `ring`'s
provider to `ureq`.

## Decision

Muster takes `ureq`'s default: `rustls` on `aws-lc-rs`. `crates/muster/Cargo.toml` keeps
`ureq` with `default-features = false, features = ["rustls", "gzip"]`, and the direct
dependencies stay four. `Cargo.lock` adds eight crates. Two of them reach the binary:
`aws-lc-rs` 1.20.0 and `aws-lc-sys` 0.48.0, which link AWS-LC into it statically.
Four of them run only while the build script of `aws-lc-sys` builds AWS-LC: `cmake`
0.1.58, `dunce` 1.0.5, `jobserver` 0.1.35 and `pkg-config` 0.3.34. The last two are
not compiled for muster's release targets: `getrandom` 0.4.4 is compiled only on
Windows, for `jobserver`, and `r-efi` 7.2.0 only on UEFI targets built with
`getrandom_backend = "efi_rng"`, for `getrandom`.
`ring` stays in `Cargo.lock` as an optional dependency of `rustls-webpki`. Nothing turns
it on, so it is neither compiled nor linked: the binary has one crypto library, AWS-LC.
A build of muster needs a Rust toolchain and a C compiler, as it did with `ring`. It
needs no CMake, NASM, Go or bindgen on the two release targets,
`x86_64-unknown-linux-gnu` and `aarch64-apple-darwin`, or for `cargo install` on Linux
or macOS.

## Alternatives considered

- **Keep `ring` through `ureq`'s `rustls-no-provider`.** The review of #39 preferred
  keeping `ring` through a feature of `ureq`, but `ureq` 3.6.0 has no feature for it.
  The only way left needs three things. First, `rustls-no-provider`, which `ureq` may
  remove or change in any minor version, so one of Dependabot's weekly bumps could
  break the build. Second, `rustls` as a fifth direct dependency. Third, code in
  `src/linear/mod.rs` that gives `ring`'s provider to `ureq`'s TLS configuration.
  Lost: that is three things to maintain against the defaults of both `ureq` and
  `rustls`, to keep a provider neither of them defaults to any more. The tree it keeps
  is eight crates smaller, but it is not different in kind: `ring` also compiles C and
  assembly in its build script.
- **Hold `ureq` at 3.5.2,** with `ureq = ">=3.1, <3.6"` in `crates/muster/Cargo.toml`.
  Lost: it also holds back every later fix in `ureq`. The first is 3.6.0's "Honor
  connection deadlines during CONNECT and TCP fallback" (ureq #1233), in the part of
  `ureq` that enforces muster's one request timeout, `REQUEST_TIMEOUT_SECS`
  (invariant 3). And Dependabot proposes the same bump again every week.

## Evidence

- `ureq`'s `Cargo.toml` at its tag `3.5.2`: `rustls = ["rustls-no-provider", "_ring",
  "rustls-webpki-roots"]`. At its tag `3.6.0`, commit 3334a22: `rustls =
  ["rustls-no-provider", "_aws-lc-rs", "rustls-webpki-roots"]`. The 3.6.0 file lists
  `rustls-no-provider` under "UNSTABLE FEATURES", and none of its features names `ring`.
- `rustls`'s `rustls/Cargo.toml` at its tag `v/0.23.49`: `default = ["aws_lc_rs",
  "logging", "prefer-post-quantum", "std", "tls12"]`. Its `aws_lc_rs` feature turns on
  `webpki/aws-lc-rs` and `aws-lc-rs/prebuilt-nasm`. Only its `ring` feature turns on
  `webpki/ring`.
- `rustls-webpki`'s `Cargo.toml` at its tag `v/0.103.16`: `ring` is optional, and only
  the `ring` feature turns it on. The `alloc` feature names it as `ring?/alloc`, which
  does not turn it on. `Cargo.lock` lists `ring` under `rustls-webpki` alone.
- The requirements pages of `aws-lc-rs` at its tag `aws-lc-sys/v0.48.0`
  (`book/src/requirements/`): a build without FIPS needs a C/C++ compiler. CMake,
  bindgen and Go are "never required" on Linux or macOS, including
  `x86_64-unknown-linux-gnu` and `aarch64-apple-darwin`. On Windows x86-64, NASM "can be
  avoided using prebuilt NASM objects", and the `aws_lc_rs` feature of `rustls` selects
  them. The macOS page says a FIPS build makes shared libraries; muster does not turn on
  FIPS, so AWS-LC is linked statically and the binary needs no system library.
- `jobserver`'s `Cargo.toml` at its tag `0.1.35`: `getrandom` is a dependency under
  `[target.'cfg(windows)'.dependencies]`.
- `getrandom`'s `Cargo.toml` at its tag `v0.4.4`: `r-efi` is a dependency only under
  `[target.'cfg(all(target_os = "uefi", getrandom_backend = "efi_rng"))'.dependencies]`.
- CI's build log on #39's first head, 02b6a4b (run 49473386043, `gates (linux)`, GitHub's
  `ubuntu-24.04` runner): the release build compiles `aws-lc-sys v0.48.0` and `aws-lc-rs
  v1.20.0`, and compiles no `ring`, `getrandom` or `r-efi`. `just quickstart` then runs
  the release binary against the fake Linear and passes.
- `cargo install muster-linear`, the install line of `README.md` and of the tutorial,
  has no `--locked`. Without it, `cargo install` ignores the crate's `Cargo.lock` and
  resolves `ureq = "3.1"` to the newest `ureq` 3. So since `ureq` 3.6.0 came out, that
  install of the published 0.5.0 already builds `aws-lc-rs`. Only the builds from this
  repository's `Cargo.lock` were still on `ring`: CI, `release.yml` (which builds with
  `--locked`) and `cargo install --locked`.

The build cost, measured from the logs of `gates (linux)` on GitHub's `ubuntu-24.04`
runner. Both logs compile every dependency, from `libc` on, in both builds:

| Step | `ring`: run 47367572803, 2026-12-04, no cache | `aws-lc-rs`: run 49473386043, 2026-12-15 |
| --- | --- | --- |
| `just lint`: clippy's dev build, "Finished in" | 17.6 s | 30.0 s |
| `just quickstart`: the release build, "Finished in" | 42.9 s | 47.0 s |
| The dependencies of that release build: from the first "Compiling" to "Compiling muster-linear" | 20.5 s | 30.2 s |
| The whole job | 116 s | 135 s |

`ci.yml` bounds the job at 4 minutes, 240 s. This change was not measured on macOS: #39
ran no macOS job, because the macOS gates run once a week (ADR 0020).

## Consequences

Easier: muster follows the default of `ureq` and of `rustls`, so a bump of `ureq` stays
a move of versions. The binary can offer the hybrid post-quantum key exchange
X25519MLKEM768 to a server that accepts it; `ureq`'s commit 9569c5d, "Check
X25519MLKEM768 is part of default TLS", tests that it is in `ureq`'s default TLS
configuration. A build from `Cargo.lock` and a `cargo install` without `--locked` now
build the same provider.

Harder: a cold build compiles AWS-LC's C code. On `ubuntu-24.04` the dependencies of a
release build take about 10 s more, and clippy's whole dev build about 12 s more.
Both stay inside `ci.yml`'s bound. The tree is 78 packages, not 70, and two of the new
ones reach the binary. The first build of `aws-lc-sys` on macOS is the next weekly macOS
run, or a run of `macos.yml` dispatched by hand on the branch.

Revisit: when `ureq` offers a stable way to choose `ring`; when a build on a release
target, or a `cargo install` on Linux or macOS, fails in `aws-lc-sys`; when a cold
`gates (linux)` job nears `ci.yml`'s 240 s bound.

## References

- Pull request #39 and its review: <https://github.com/appshapes/muster/pull/39>
- ADR 0002 (the TLS stack), ADR 0003 (the allowlist of direct dependencies), ADR 0020
  (the weekly macOS gates)
- `ureq` and its changelog: <https://github.com/algesten/ureq>
- `rustls`: <https://github.com/rustls/rustls>; `rustls-webpki`:
  <https://github.com/rustls/webpki>
- `aws-lc-rs`, `aws-lc-sys` and their requirements pages: <https://github.com/aws/aws-lc-rs>
