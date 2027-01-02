# Qualimap

Qualimap generates quality reports from sequencing alignments and read counts for individual samples or groups of samples.

Qualimap is developed by the [Qualimap project](http://qualimap.conesalab.org/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `qualimap` · `2.3-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/qualimap/2.3-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/qualimap) and [GHCR](https://github.com/taffish/qualimap/pkgs/container/qualimap).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Graphical Interface](#graphical-interface) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Qualimap 2.3** provides `qualimap` for command-line quality reports, including BAM QC and RNA-seq QC. Select `qualimap-gui` after the TAFFISH launcher for the Java desktop in a browser. Keep the session on localhost and use `--password` to require a VNC password.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install qualimap 2.3-r1
```

## Quick Start

Use a coordinate-sorted alignment file (`sample.bam`) and a fresh `sample_bamqc/` output path.

```sh
taf-qualimap-v2.3-r1 qualimap bamqc -bam sample.bam -outdir sample_bamqc
```

Look in `sample_bamqc/` for the BAM quality report.

## Usage

### CLI Use

Qualimap's own command line follows:

```text
qualimap <tool_name> <tool_options>
```

Because this is a TAFFISH `taf-app` with command mode, the recommended form is
to name the upstream command explicitly:

```sh
taf-qualimap qualimap bamqc -bam sample.bam -outdir sample_bamqc
taf-qualimap qualimap rnaseq -bam rnaseq.bam -gtf genes.gtf -outdir rnaseq_qc
taf-qualimap qualimap counts -d counts_design.tsv -outdir counts_qc
taf-qualimap qualimap multi-bamqc -d reports.tsv -outdir multi_bamqc
```

To pass option-leading arguments to the default upstream command:

```sh
taf-qualimap -- --help
```

Qualimap does not provide a clean separate `--version` command. The upstream
version banner is checked through `qualimap --help` and reports `QualiMap v.2.3`.

### TAFFISH help

```sh
taf-qualimap-v2.3-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/qualimap/2.3-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Graphical Interface

### GUI Mode

Qualimap also has a Java GUI. In TAFFISH, the command-line interface remains the
default reproducible surface, and GUI mode is provided by the helper
`qualimap-gui`.

Start a temporary noVNC session with Docker:

```sh
TAFFISH_CONTAINER_BACKEND=docker \
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801" \
taf-qualimap qualimap-gui
```

The helper prints the browser URL when it starts:

```text
http://127.0.0.1:5801/vnc.html?autoconnect=1&resize=scale
```

Podman is similar:

```sh
TAFFISH_CONTAINER_BACKEND=podman \
TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:5801:5801" \
taf-qualimap qualimap-gui
```

If host port `5801` is occupied, keep the container port at `5801` and change
the host port plus the printed URL hint:

```sh
TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5802:5801" \
taf-qualimap qualimap-gui --host-port 5802
```

For a remote server, create an SSH tunnel first:

```sh
ssh -L 5801:127.0.0.1:5801 user@server
```

Then open the same localhost URL in your local browser. Press `Ctrl-C` in the
terminal to stop the GUI session; Docker and Podman runs embed `--init` for more
predictable child-process cleanup.

Useful GUI helper options:

```text
--geometry WxH        virtual screen size, default 1280x800
--port PORT           noVNC HTTP port inside the container, default 5801
--host-port PORT      host port shown in the printed URL
--java-mem-size SIZE  Java heap size passed to Qualimap
--password PASS       require a VNC password
```

The default examples bind the host port to `127.0.0.1`. Do not expose the
noVNC port to a shared network unless you add `--password` or put it behind
site-level access control. noVNC is served over plain HTTP in the container.

## Inputs and Outputs

BAM QC accepts SAM or BAM alignments. The RNA-seq example also supplies a GTF annotation. The counts and multi-sample examples use TSV files for the study design and report list, respectively. Each writes to a separate directory.

## Technical Details

Release: [v2.3-r1](https://github.com/taffish/qualimap/tree/v2.3-r1) · [Package manifest](https://github.com/taffish/qualimap/blob/40a9411c04d454ba9bb72dba4b793c549b0c0d53/taffish.toml) · Image: `ghcr.io/taffish/qualimap:2.3-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [Qualimap](http://qualimap.conesalab.org/) 2.3, a Java/R
application for quality control of high-throughput sequencing alignments and
derived count data.

</details>

<details>
<summary>Package Identity</summary>

| field | value |
| --- | --- |
| name | `qualimap` |
| command | `taf-qualimap` |
| version | `2.3-r1` |
| kind | `tool` |
| image | `ghcr.io/taffish/qualimap:2.3-r1` |
| upstream | Qualimap 2.3 official ZIP |
| runtime version | `QualiMap v.2.3`, built 2023-05-19 |

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install qualimap
```

After installation, check the installed command:

```sh
taf-qualimap --help
taf-qualimap --version
```

</details>

<details>
<summary>Packaged Qualimap Tools</summary>

This image exposes the official Qualimap launcher and preserves the upstream
tool names:

| tool | purpose |
| --- | --- |
| `bamqc` | QC for SAM/BAM alignments |
| `rnaseq` | RNA-seq alignment QC using a GTF annotation |
| `counts` | counts table QC |
| `multi-bamqc` | comparison of multiple BAM QC reports |
| `clustering` | epigenomic signal clustering |
| `comp-counts` | compute feature counts from alignments and GTF |

The image includes OpenJDK 17, R, Debian-packaged R dependencies, and the
archived `gsmoothr`/`Repitools` packages needed by Qualimap's GUI and legacy
clustering checks. The upstream launcher is patched only to remove the obsolete
Java `MaxPermSize` VM option, which modern OpenJDK rejects.

</details>

<details>
<summary>Platform Notes</summary>

Qualimap's official 2.3 ZIP is platform-independent Java/R code. This app is
intended to build native images for both `linux/amd64` and `linux/arm64`.

GUI mode is best supported with Docker or Podman because it needs a long-running
HTTP port and VNC session. Apptainer GUI behavior is site-dependent. CLI mode is
the primary reproducible mode.

</details>

<details>
<summary>Boundaries</summary>

Qualimap's official manual lists several R/Bioconductor packages. Most R
runtime dependencies used by this image come from Debian 12 packages, including
`NOISeq`, `Rsamtools`, `GenomicFeatures`, and `rtracklayer`.

`gsmoothr` and `Repitools` are installed from fixed source tarballs with
checksum verification because `Repitools` is not packaged in Debian 12. This
avoids the GUI startup warning about missing R packages and keeps the upstream
`clustering` entry available. The smoke suite verifies package imports and
small report paths, but full scientific validation of real clustering analyses
remains a dataset-level responsibility.

</details>

<details>
<summary>Smoke Coverage</summary>

The release smoke checks:

- upstream Qualimap 2.3 banner and public tool help
- Java and R runtime availability
- R package imports for the packaged Qualimap report dependencies
- a minimal SAM alignment through `qualimap bamqc`
- a minimal two-sample report through `qualimap multi-bamqc`
- a minimal counts table through `qualimap counts`
- `qualimap-gui` help and noVNC startup

The smoke is deliberately small. It verifies container functionality and basic
runtime dependencies, not scientific interpretation of real datasets.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0-only.

### Upstream And Citation

- Homepage: <http://qualimap.conesalab.org/>
- Manual: <http://qualimap.conesalab.org/doc_html/index.html>
- Download: <https://bitbucket.org/kokonech/qualimap/downloads/qualimap_v2.3.zip>
- License: GPL-2.0-only

If you use Qualimap 2, cite:

Okonechnikov, K., Conesa, A., & García-Alcalde, F. (2016). Qualimap 2:
advanced multi-sample quality control for high-throughput sequencing data.
Bioinformatics. DOI: `10.1093/bioinformatics/btv566`; PMID: `26428292`.

The original Qualimap paper is:

García-Alcalde et al. (2012). Qualimap: evaluating next generation sequencing
alignment data. Bioinformatics. DOI: `10.1093/bioinformatics/bts503`; PMID:
`22914218`.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
