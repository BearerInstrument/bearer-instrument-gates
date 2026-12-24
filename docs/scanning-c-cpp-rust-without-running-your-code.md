# Scanning C, C++ and Rust in GitLab CI without running your code

Most pipeline security tools start by building your project. For C, C++ and Rust that is the dangerous step: a `build.rs`, a proc macro, a Makefile target or an install hook is code, and a pull request can change it. A scanner that builds first hands an attacker a runner.

We built **Bearer Instrument Gates** around the opposite rule: *nothing from your repository is executed*. It is a GitLab CI/CD component that reads the repository as data.

## What it runs

One include adds seven jobs:

- **Secrets:** gitleaks over the working tree.
- **Dependencies:** osv-scanner and trivy over manifests and lockfiles.
- **SBOM:** a CycloneDX SBOM from syft, attached to the pipeline as a GitLab report. Optionally, the decision step flags components under licences you list.
- **C/C++:** cppcheck and clang-tidy in syntax-only mode, without a compile database taken from the repository.
- **Rust:** cargo-audit and cargo-deny, run on a scratch copy and never as a build.
- **Dockerfiles:** hadolint.
- **Decision:** one job, always last, applies your thresholds and allowlist and is the only job that fails the pipeline.

Every gate has a switch. `mode: warn` reports without failing, so you can trial it on an existing project.

## Design choices that matter

**You build the tools image.** The component takes your image as its one required input. You build it from the release's `Dockerfile.layer` and pin it by digest, so a template update can never swap the tools under you.

**Unanalysable code blocks by default.** If clang cannot parse a file, that is a finding, not a silent skip. A scanner that quietly skips what it cannot read gives a false green.

**Allowlist entries expire.** Each one needs a reason and an end date. Expired or incomplete entries are not applied, and the summary lists them.

**Releases never change results behind your back.** Minor releases only add optional, off-by-default features. Anything that could change a pass or fail is a major release.

## What it does not do

It is not a penetration test and does not promise to find every vulnerability. It has no dynamic testing (DAST), because that needs a running application. clang-tidy runs without your real build flags, and the dependency gates need network access to their advisory databases. It is new: it has run in our own self-test project on gitlab.com, not yet on large third-party repositories.

## Try it

It is a commercial product, licensed per organisation. If you maintain C, C++ or Rust firmware or systems code on GitLab and want to evaluate it, write to info@socialismcultureinc.co, or see https://socialismcultureinc.co/bearer-instrument-gates.html.

*SOCIALISM CULTURE INC is an SBA-certified woman-owned small business.*
