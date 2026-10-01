# 1. Nextflow Installation Guide

## Which version to use

Nextflow uses **calendar versioning**: `<year>.<month>.<patch>`, so `26.04.3` is the third patch of the April 2026 release. Stable releases come out in **April and October** each year; edge releases monthly.

| | Recommendation |
|---|---|
| **Use this** | The latest stable release (currently the `26.04.x` line; `26.10.x` is due October 2026) |
| **Minimum for MycoPops** | 23.04.0, as declared in `nextflow.config` |
| **Tested with** | 25.04.6 — the version `run_mycopops.sbatch` loads on Setonix |
| **Avoid** | Edge releases (`*-edge`) unless you need a specific unreleased fix |

Any release from 24.04 onwards works with current nf-core tools. The old advice to stay on 22.10/23.10 for nf-core 2.14 no longer applies — nf-core tools 4.x works with current Nextflow, and 2.14 is three major versions out of date.

## Prerequisites

> **Java 17 is now required.** Support for Java 8 and 11 was **dropped in Nextflow 25.04**. If you are following older instructions that say "Java 8 or later", they will not work.

* **Java 17 or later** (up to Java 26 is supported)
* **Bash 3.2 or later**
* A POSIX system: Linux, macOS, or Windows via WSL2

Check what you have:

```bash
java -version
```

### Installing Java with SDKMAN (recommended)

SDKMAN is what the Nextflow docs recommend, because it installs Java per-user with no sudo and lets you switch versions:

```bash
# Install SDKMAN
curl -s https://get.sdkman.io | bash

# Open a NEW terminal, then install Java 17
sdk install java 17.0.10-tem

# Verify
java -version
```

On a cluster like Setonix, Java usually comes with the Nextflow module instead — see [Method 0](#method-0-hpc-modules-setonix-and-other-clusters).

---

### Method 0: HPC modules (Setonix and other clusters)

On a managed cluster, do **not** install Nextflow yourself. Use the module system, which provides a matching Java:

```bash
# See what's available
module avail nextflow

# Load a specific version
module load nextflow/25.04.6

# Verify
nextflow -version
```

This is what `run_mycopops.sbatch` does. If the version in that script no longer exists, run `module avail nextflow` and update