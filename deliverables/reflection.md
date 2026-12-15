# Maintaining secure systems with SBOMs and patching
Vincen Ly · ENG 298 · Module 7, Lab 2

## What changed
My Codespace ran Debian 12 (Bookworm). After refreshing the package index, I upgraded all 21 available packages. APT listed no remaining upgrades. The package comparison showed why the inventory count stayed the same even though the software changed.

| Package | Before | Target installed |
|---|---|---|
| apt | 2.6.1 | 2.6.2 |
| libc6 | 2.36-9+deb12u14 | 2.36-9+deb12u15 |
| patch | 2.7.6-7 | 2.7.6-7+deb12u1 |

| Terminal summary | Before | After |
|---|---:|---:|
| Syft packages | 1,891 | 1,891 |
| Grype matches | 2,102 | 2,028 |
| Critical | 178 | 74 |
| High | 1,280 | 568 |
| Medium | 1,063 | 696 |
| Low | 125 | 118 |
| Negligible | 973 | 973 |
| Unknown | 2,209 | 487 |

Grype reported 74 fewer matches. Its displayed severity counts exceed the match totals, so I recorded them separately. Syft also skipped protected directories, which limits coverage.

## One finding I checked
Grype flagged zlib1g-dev for [CVE-2023-45853](https://nvd.nist.gov/vuln/detail/CVE-2023-45853) in both scans. NVD explains that an unusually long filename, comment or extra field can cause MiniZip to miscalculate a buffer size and write beyond allocated memory. [Debian’s tracker](https://security-tracker.debian.org/tracker/CVE-2023-45853) says Bookworm’s zlib build excludes that MiniZip code, so this match alone does not establish exposure.

## Reflection

**Complete mediation.** Each time a process tries to open a protected file, the system should check its current permissions for the requested operation. Patching can close bugs that let a process bypass that check.

**Why generate another SBOM?** Both inventories showed 1,891 packages, yet apt changed from 2.6.1 to 2.6.2. The second SBOM lets me check which versions are actually present and scan those versions for remaining issues.

**Why does delaying updates matter?** Delays leave known weaknesses in place even when a fix is available. A vulnerable shared library can put several programs at risk until the organization updates it.

**How does this fit the secure design lifecycle?** I measured the starting state, applied updates and checked the result. Seeing Grype still report findings after APT showed no pending updates taught me to review remaining risks and repeat the checks over time.

[View the terminal screenshots](evidence.md)
