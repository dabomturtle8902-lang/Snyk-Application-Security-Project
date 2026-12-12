# Snyk Application Security | Vulnerability Assessment and Remediation

**Security Engineering Portfolio Project** · **Leah Tarbert**

A hands-on software composition analysis (SCA) exercise using **Snyk CLI** to assess vulnerable application dependencies, perform a targeted remediation, and validate the security impact through repeat testing. The project also includes a GitHub-integrated Java/Maven security assessment.

[**View the full project report (PDF)**](https://github.com/user-attachments/files/36268276/Snyk_Support_Engineer_Take_Home_Activity_FINAL1.pdf)

## Project at a Glance

| Metric | Result |
| --- | ---: |
| Vulnerabilities identified in initial scan | **140** |
| Vulnerabilities remaining after remediation | **129** |
| Vulnerabilities reduced | **11 (7.9%)** |
| Critical findings | **6 → 5** |
| Dependency updated | **`humanize-ms` 1.0.1 → 1.2.1** |

> **Scope:** This was a security assessment of an intentionally vulnerable training repository. A reduction in findings is not equivalent to complete remediation; **129 vulnerabilities remained** in the final scan.

## Objective

Evaluate vulnerable open-source dependencies in a JavaScript application, identify a focused remediation opportunity, and demonstrate the ability to verify results without making unnecessary changes to the application. Compare command-line scanning with GitHub-integrated Snyk analysis of a separate Java/Maven training repository.

## Technologies and Skills

**Tools:** Snyk CLI, Git, GitHub, Node.js, npm, Java, Maven, macOS Terminal

**Security concepts:** Software Composition Analysis (SCA), dependency vulnerability assessment, remediation validation, vulnerability severity, monitoring, technical documentation

## Methodology

1. **Environment setup:** Installed and authenticated Snyk CLI, then verified the CLI installation.
2. **Initial assessment:** Ran `snyk test` against the provided `snyk-fixtures/js-nested-manifest` training project.
3. **Baseline monitoring:** Used `snyk monitor` to capture a project snapshot for ongoing visibility.
4. **Targeted remediation:** Updated the `humanize-ms` dependency from **1.0.1** to **1.2.1**, selecting a limited change rather than introducing unrelated package upgrades.
5. **Validation:** Reinstalled dependencies and ran another `snyk test` to compare findings with the original baseline.
6. **Additional analysis:** Examined the `snyk-labs/java-goof` repository through GitHub integration and compared project discovery with CLI scanning.

### Representative Commands

```bash
snyk --version
snyk test
snyk monitor
```

The full report includes the remediation rationale, observed results, and supporting screenshots.

## Vulnerability Assessment Results

| Severity | Initial Scan | Post-Remediation | Reduction |
| --- | ---: | ---: | ---: |
| Critical | 6 | 5 | 1 |
| High | 61 | 57 | 4 |
| Medium | 62 | 56 | 6 |
| Low | 11 | 11 | 0 |
| **Total** | **140** | **129** | **11** |

**Outcome:** The targeted dependency change was followed by a reduction of **11 reported vulnerabilities**, or approximately **7.9%** of the original findings.

## Extra Credit: Java and Maven Assessment

As an additional exercise, I forked the `snyk-labs/java-goof` training project and connected it to Snyk through GitHub. Snyk discovered multiple project manifests; for example, the imported `log4shell-client/pom.xml` project reported **9 vulnerabilities** (**2 Critical, 3 High, 4 Medium**).

This comparison helped illustrate how vulnerability results depend on **the scanned manifest, dependency resolution, repository context, and the point in time of the scan**.

## Visual Evidence and Screenshots

The following images are **actual screenshots from my Snyk assessment**, showing the vulnerability scan, targeted fix, validation, and additional GitHub integration analysis.

### 1. Initial vulnerability scan

![Snyk CLI baseline scan showing 140 vulnerabilities](./initial_scan.jpg)

**Baseline:** 140 findings, including 6 Critical, 61 High, 62 Medium, and 11 Low.

### 2. Targeted dependency remediation

![Evidence of humanize-ms dependency version update](./dependency_fix.jpg)

Updated `humanize-ms` from **1.0.1** to **1.2.1** to address identified dependency vulnerabilities.

### 3. Validation after remediation

![Snyk CLI follow-up scan showing 129 remaining vulnerabilities](./post_fix_scan.jpg)

**Post-fix:** 129 remaining findings. The repeat scan documented **11 fewer findings** than the baseline.

### 4. Extra credit: GitHub-integrated Java/Maven analysis

![Evidence of GitHub-integrated Snyk Maven project analysis](./github_import.jpg)

Compared local Snyk CLI results with GitHub-integrated analysis of the `java-goof` training repository and its individual Maven manifests.

**[View the full technical report with additional screenshots (PDF)](https://github.com/user-attachments/files/36268276/Snyk_Support_Engineer_Take_Home_Activity_FINAL1.pdf)**

## Key Takeaways

- Security remediation should be **measured and verified**, not assumed after a dependency change.
- A focused update can reduce exposure while limiting unnecessary application changes.
- CLI scans and repository integrations may report different results when they analyze **different dependency manifests or project boundaries**.
- Clear documentation and reproducible evidence help communicate technical security findings to developers and stakeholders.

## Full Technical Report

**[Open the Snyk Project PDF](https://github.com/user-attachments/files/36268276/Snyk_Support_Engineer_Take_Home_Activity_FINAL1.pdf)**

Includes the step-by-step workflow, scan results, remediation details, troubleshooting notes, and screenshots.

## About the Author

**Leah Tarbert**

I am passionate about application security, secure software engineering, and understanding how vulnerabilities affect real systems. My background in telecommunications, cybersecurity, and programming motivates me to explore new tools, build practical projects, and continuously improve my technical skills.

[GitHub Profile](https://github.com/dabomturtle8902-lang)

---

*This repository documents an educational security assessment. The original training applications are maintained by their respective owners; this repository does not claim authorship of those applications.*
