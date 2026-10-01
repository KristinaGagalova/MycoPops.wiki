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

This is what `run_mycopops.sbatch` does. If the version in that script no longer exists, run `module avail nextflow` and update the `module load` line to a version that does.

### Method 1: Install Nextflow yourself

**For users who have no module system and no admin rights.** Every step below installs into your own home directory, so no `sudo` is needed at any point. Follow it from the top if you are starting with nothing.

**Step 1 — check whether you already have a usable Java.**

```bash
java -version
```

If that prints version 17 or higher, skip to step 3. If it prints 8 or 11, or says "command not found", do step 2.

**Step 2 — install Java 17 with SDKMAN (no admin rights needed).**

```bash
curl -s https://get.sdkman.io | bash
```

Now **open a new terminal** (SDKMAN only becomes available in a fresh shell), then:

```bash
sdk install java 17.0.10-tem
java -version
```

**Step 3 — download Nextflow.**

```bash
curl -s https://get.nextflow.io | bash
```

This leaves a `nextflow` file in your current directory.

**Step 4 — put it somewhere permanent and on your PATH.**

```bash
chmod +x nextflow
mkdir -p $HOME/.local/bin
mv nextflow $HOME/.local/bin/

# Only needed if $HOME/.local/bin isn't already on your PATH
echo 'export PATH=$PATH:$HOME/.local/bin' >> ~/.bashrc
```

Open a new terminal, or run `source ~/.bashrc`, so the change takes effect.

**Step 5 — verify.**

```bash
nextflow info
```

This prints the Nextflow version *and* the Java version it is using. Use it rather than `nextflow -version`: when Nextflow fails to start, the Java version is the first thing to check.

If you want Nextflow available to every user on the machine and you do have admin rights, use `sudo mv nextflow /usr/local/bin/` in step 4 instead.

### Method 2: Conda / Mamba

This still works, but the Nextflow documentation now **warns against it**, because conda packages can lag behind, pull in conflicting dependencies, and pick up a Java version that Nextflow doesn't support. Prefer Method 0 or 1. If you do use it:

```bash
conda install -c bioconda nextflow
nextflow info      # check the Java version it picked up is 17+
```

### Method 3: Specific version, offline, or pinned

To run a particular version without reinstalling, set `NXF_VER` — Nextflow downloads and caches it on demand:

```bash
# Just this once
NXF_VER=25.04.6 nextflow run main.nf ...

# For the whole session
export NXF_VER=25.04.6
```

This is the cleanest way to make sure everyone on a project runs the same version. For a machine with no internet, download the standalone `-dist` distribution on a connected machine and copy it across; see the [Nextflow install docs](https://docs.seqera.io/nextflow/install).

### Keeping Nextflow up to date

```bash
nextflow self-update                 # latest stable
NXF_EDGE=1 nextflow self-update      # latest edge (not recommended for production)
```

Nextflow prints a notice when a newer version exists, for example `Nextflow 26.04.6 is available - Please consider updating`. That is informational; your run is not affected.

> Homebrew (`brew install nextflow`) and Snap (`snap install nextflow --classic`) exist but are not among the officially documented methods, and tend to lag. Use them only if you already manage your tools that way.

---

## Verification and testing

```bash
# Version, plus the Java version in use
nextflow info

# Help
nextflow -help

# Run the built-in hello pipeline
nextflow run nextflow-io/hello
```

The hello pipeline prints four greetings, one per parallel task:

```
Bonjour world!
Ciao world!
Hello world!
Hola world!
```

The **order varies between runs**, because the four tasks run in parallel. That is expected, not a fault.

If this works, Nextflow and Java are set up correctly.

## Windows

Install WSL2 and a Linux distribution (for example Ubuntu from the Microsoft Store), then follow the Linux instructions inside WSL2. Nextflow does not run natively on Windows.

---

# 2. nf-core Installation Guide

nf-core is a community collection of curated Nextflow pipelines. The **nf-core tools** package is what you need for working with nf-core *modules* — in MycoPops it is used to install and track the module wrappers under `modules/nf-core/`.

## Which version to use

**Use the current release, 4.1.0 or newer.** Version 2.14 has a known crash: when it needs to ask a question it dies with `AttributeError: 'VSplit' object has no attribute 'content'`, caused by an incompatibility between the `questionary` and `prompt_toolkit` versions it pulls in. Version 4.x does not have this problem — it reports a clear error message instead.

**Commands were reorganised in version 3.0.** Pipeline-level commands moved under a `pipelines` group:

| Old (2.x) | Current (4.x) |
|-----------|---------------|
| `nf-core lint` | `nf-core pipelines lint` |
| `nf-core create` | `nf-core pipelines create` |
| `nf-core download` | `nf-core pipelines download` |
| `nf-core modules install` | `nf-core modules install` (unchanged) |
| `nf-core subworkflows install` | `nf-core subworkflows install` (unchanged) |

The module and subworkflow commands MycoPops uses are unchanged, so existing notes about them still apply.

## Prerequisites

* **Python 3.10 or later** (nf-core 4.x requires `>=3.10`)
* Git
* Nextflow (see part 1)

## Method 1: Virtual environment (recommended)

Keeping nf-core in its own environment avoids breaking your system Python and makes the version obvious:

```bash
# Create and activate
python3 -m venv ~/nfcore-env
source ~/nfcore-env/bin/activate          # Linux/macOS
# ~/nfcore-env\Scripts\activate           # Windows

# Install
pip install nf-core

# Verify
nf-core --version
```

Remember to `source ~/nfcore-env/bin/activate` in each new terminal before using `nf-core`.

## Method 2: pip, user install

```bash
# Latest release
pip install --user nf-core

# A specific version
pip install --user nf-core==4.1.0

# Add