# Bearer Instrument Gates

Security and quality gates for **C, C++ and Rust** repositories, as a **GitLab CI/CD component**.
One `include:` in `.gitlab-ci.yml`, and every pipeline gets secret scanning, dependency checks, an SBOM, C/C++ analysis, Rust audits and Dockerfile linting. One job at the end decides pass or fail.

**It never runs your code.** No build, no tests, no `build.rs`, no install hooks. The gates read your repository as data, so a hostile pull request cannot execute anything in the scan.

This repository is the public description of the product. The component itself is proprietary and is distributed to licensed organisations from a private GitLab project.

## What it checks

| Job | Tools | What it does |
|---|---|---|
| `gate-secrets` | gitleaks | Secrets in the working tree |
| `gate-deps` | osv-scanner, trivy | Known vulnerabilities in dependency manifests and lockfiles |
| `gate-sbom` | syft | A CycloneDX SBOM, attached to the pipeline as a GitLab report |
| `gate-cpp` | cppcheck, clang-tidy | Syntax-only C/C++ analysis, with no compile database taken from the repository |
| `gate-rust` | cargo-audit, cargo-deny | Advisories, licences and sources |
| `gate-docker` | hadolint | Static Dockerfile lint |
| `gate-decision` | decision script | Runs last. The only job that decides pass or fail |

Each gate has its own switch. `mode: block` fails the pipeline on findings above your thresholds; `mode: warn` only reports.

## Use

```yaml
include:
  - component: $CI_SERVER_FQDN/<your-group>/bearer-instrument-gates/gates@2.1.1
    inputs:
      image: <your tools image, pinned by digest>
      mode: block
```

Only `image` is required. You build the tools image yourself from the `Dockerfile.layer` of the release you use, so the tools in your pipeline are the ones you pinned. Pin an exact component version.

## Optional features (all off by default)

- **Merge-request mode:** scan only the C/C++ files and Dockerfiles changed in the merge request.
- **SBOM licence check:** fail on components under licences you list.
- **Extra C/C++ file extensions**, for example `.ino`.
- **A time limit** for each scanner.
- **GitLab SAST report output**, plus a SARIF file with every run.

Thresholds and an allowlist (each entry needs a reason and an expiry date) live in a policy file in your repository.

## Reports

A Markdown and JSON summary, a GitLab Code Quality report, the CycloneDX SBOM, and a SARIF file.

## What it is not

- It is not a penetration test and does not promise to find every vulnerability, secret or defect.
- No dynamic testing (DAST). That needs a running application, and this component never runs your code.
- clang-tidy runs without your real build flags, because the component never runs your build. Files clang cannot parse are reported as not analysed, and by default that blocks.
- The dependency and Rust gates need network access to their advisory databases. Without it they fail closed.
- Findings come from advisory databases at scan time, so results change over time.
- It is new. It has run in our own self-test project on gitlab.com. It has not yet been run on large third-party repositories on GitLab.

## Licence and contact

Commercial licence, per organisation. It is not open source and may not be resold.
Prices and terms: write to **info@socialismcultureinc.co**. Product page: https://socialismcultureinc.co/bearer-instrument-gates.html

Bearer Instrument Gates is made by SOCIALISM CULTURE INC, an SBA-certified woman-owned small business.
