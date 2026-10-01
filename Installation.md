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

# Add to PATH if needed, then open a new terminal
echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc

# Verify
nf-core --version
```

## Method 3: Conda / Mamba

```bash
# In its own environment, with a Python version nf-core supports
conda create -n nfcore -c bioconda -c conda-forge nf-core python=3.12
conda activate nfcore

nf-core --version
```

Installing into your base environment is what produced the dependency clash behind the 2.14 crash, so use a named environment.

## Method 4: Development version

```bash
git clone https://github.com/nf-core/tools.git
cd tools
pip install -e .

# Or straight from the dev branch
pip install git+https://github.com/nf-core/tools.git@dev
```

## Using nf-core tools with MycoPops

Two things to know when adding a module to this pipeline:

**Run it from the repository root.** nf-core reads `.nf-core.yml` in the current directory to recognise the project. From anywhere else it warns `'repository_type' not defined` and then tries to ask you interactively:

```bash
cd /path/to/MycoPops          # the folder containing main.nf and .nf-core.yml
nf-core modules install samtools/faidx
```

Alternatively, point at the repository with `--dir /path/to/MycoPops`.

**Pin the commit.** MycoPops installs every nf-core module from one commit, so versions stay consistent. Pass `--sha`:

```bash
SHA=6d46786420b4d7bc88eba026eb389c0c5535d120
nf-core modules install samtools/faidx --sha $SHA
```

Without `--sha` you get the newest version of the module, whose inputs may not match what the pipeline's subworkflows expect.

Useful options for `nf-core modules install`:

| Option | What it does |
|--------|--------------|
| `--dir`, `-d` | Pipeline directory (default: current directory) |
| `--sha`, `-s` | Install the module at a specific commit |
| `--force`, `-f` | Reinstall a module that is already present |
| `--prompt`, `-p` | Choose the module version interactively |

---

# 3. Singularity / Docker Installation

MycoPops runs every tool in a container, so you need one container engine. You do **not** need to install bwa-mem2, GATK, samtools, Picard, bcftools or fastp yourself — Nextflow pulls an image for each one.

| Where you are | Use |
|---------------|-----|
| Setonix or another HPC | Singularity (or Apptainer) via the module system |
| Your own Linux machine | Docker, or Apptainer if you lack root |
| macOS | Docker Desktop |

## Singularity on an HPC (Setonix)

Already installed; load it as a module:

```bash
module avail singularity
module load singularity/4.1.0-slurm
singularity --version
```

Then run the pipeline with `-profile pawsey_setonix,singularity`, as `run_mycopops.sbatch` does.

Images are cached, so the first run is slower while they download. On Setonix the `pawsey_setonix` profile caches them under `$MYSOFTWARE/.nextflow_singularity`, which survives the `/scratch` purge.

## Installing Singularity or Apptainer yourself

**For users on their own Linux machine, with no module system.**

There are two projects with a shared ancestry, and Nextflow treats them as equivalent — `-profile singularity` works with either, so pick whichever installs more easily for you:

| | |
|---|---|
| **Apptainer** | The Linux Foundation continuation of the original project. Easiest to install: official Ubuntu PPA, Debian/RHEL packages, and a no-root option |
| **SingularityCE** | Sylabs' continuation. Prebuilt packages for Ubuntu LTS and RHEL derivatives, otherwise build from source |

### Apptainer (easiest)

**Ubuntu — official PPA:**

```bash
sudo add-apt-repository -y ppa:apptainer/ppa
sudo apt update
sudo apt install -y apptainer

apptainer --version
```

> Apptainer is **not** in Ubuntu's default repositories, so `apt install apptainer` without adding the PPA first will fail.

**Debian 11/12 — .deb from the release page:**

```bash
sudo apt update && sudo apt install -y wget
cd /tmp
wget https://github.com/apptainer/apptainer/releases/download/v1.5.4/apptainer_1.5.4_amd64.deb
sudo apt install -y ./apptainer_1.5.4_amd64.deb
```

Replace `1.5.4` with the current version from the [Apptainer releases page](https://github.com/apptainer/apptainer/releases).

**RHEL / Rocky / Alma / Fedora — EPEL:**

```bash
sudo dnf install -y epel-release
sudo dnf install -y apptainer
```

**No admin rights at all?** There is an official script that installs a relocatable, unprivileged build into a directory you choose:

```bash
curl -s https://raw.githubusercontent.com/apptainer/apptainer/main/tools/install-unprivileged.sh \
    | bash -s - $HOME/apptainer

export PATH=$HOME/apptainer/bin:$PATH
apptainer --version
```

Add that `export PATH` line to your `~/.bashrc` to make it permanent. This is the option to use on a shared machine where you cannot install packages.

### SingularityCE

**Prebuilt packages.** Sylabs publishes `.deb` packages for current Ubuntu LTS releases and `.rpm` packages for supported RHEL derivatives on the [SingularityCE releases page](https://github.com/sylabs/singularity/releases). Download the one matching your distribution and install it:

```bash
# Ubuntu LTS, substituting the file you downloaded
sudo apt install -y ./singularity-ce_<version>_amd64.deb

singularity --version
```

The packages are unsigned, but SHA256 checksums are published alongside them — check one before installing.

**Building from source** is only necessary if no package matches your distribution. You need Go (one of the two most recent stable versions; install from the official binaries rather than your distribution's repository, which is often too old) plus build dependencies:

```bash
# Debian / Ubuntu
sudo apt-get install -y \
    autoconf automake cryptsetup fuse2fs git fuse \
    libfuse-dev libseccomp-dev libtool pkg-config runc \
    squashfs-tools squashfs-tools-ng uidmap wget zlib1g-dev
# Ubuntu 24.04 and newer additionally need libsubid-dev
```

```bash
# RHEL / Rocky / Alma
sudo dnf groupinstall -y 'Development Tools'
sudo dnf install -y \
    autoconf automake crun cryptsetup fuse fuse3 fuse3-devel \
    git libseccomp-devel libtool shadow-utils-subid-devel \
    squashfs-tools wget zlib-devel
```

Then, from the unpacked source:

```bash
./mconfig && make -C ./builddir && sudo make -C ./builddir install
```

See the [SingularityCE admin guide](https://docs.sylabs.io/guides/latest/admin-guide/installation.html) for the full procedure.

### Checking it works

```bash
# Either command, depending on what you installed
apptainer --version
singularity --version

# Pull and run a small image end to end
singularity run docker://hello-world
```

## Docker

```bash
# Ubuntu/Debian
sudo apt-get update && sudo apt-get install -y docker.io

# Let your user run Docker without sudo, then log out and back in
sudo usermod -aG docker $USER

docker --version
docker run hello-world
```

Then run with `-profile docker`.

> Docker requires root or membership of the `docker` group, which is why clusters use Singularity/Apptainer instead.

## Verifying containers work

The quickest end-to-end check is a stub run, which exercises the whole pipeline without doing real work:

```bash
nextflow run main.nf -stub-run \
    --input samplesheet.csv \
    --fasta /path/to/reference.fasta \
    --genome_size 140000000 \
    --outdir test_out \
    -profile singularity
```

If that completes, Nextflow, Java and your container engine are all working together.

---

## Sources

* [Nextflow installation documentation](https://docs.seqera.io/nextflow/install) — Java 17 requirement, install methods
* [Updating Nextflow](https://docs.seqera.io/nextflow/updating-nextflow) — release cadence, `self-update`, `NXF_VER`
* [Migrating to 25.04](https://www.nextflow.io/docs/latest/migrations/25-04.html) — the Java version change
* [nf-core tools installation](https://nf-co.re/docs/nf-core-tools/installation)
* [nf-core on PyPI](https://pypi.org/project/nf-core/) — current version and Python requirement
* [Apptainer admin installation guide](https://apptainer.org/docs/admin/main/installation.html) — PPA, .deb, EPEL and unprivileged install
* [SingularityCE admin installation guide](https://docs.sylabs.io/guides/latest/admin-guide/installation.html) — prebuilt packages and build-from-source prerequisites