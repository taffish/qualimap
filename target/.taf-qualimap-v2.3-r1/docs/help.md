taf-qualimap 2.3-r1

Qualimap 2.3 for sequencing alignment quality control. This package keeps
the upstream command-line interface as the default entry and also provides an
optional browser-accessible GUI helper.

Usage:
  taf-qualimap --help
  taf-qualimap --version
  taf-qualimap -- --help
  taf-qualimap qualimap <tool> [tool options]
  taf-qualimap qualimap-gui [gui options]

Wrapper options:
  --help       show this TAFFISH help
  --version    show the TAFFISH package version
  --compile    print generated shell code
  --           pass following option-leading args to the default qualimap command

Default upstream command:
  The default command is qualimap.

  Upstream help:
    taf-qualimap -- --help

  Recommended command-mode form:
    taf-qualimap qualimap bamqc -bam sample.bam -outdir sample_bamqc
    taf-qualimap qualimap rnaseq -bam rnaseq.bam -gtf genes.gtf -outdir rnaseq_qc
    taf-qualimap qualimap counts -d counts_design.tsv -outdir counts_qc
    taf-qualimap qualimap multi-bamqc -d reports.tsv -outdir multi_bamqc

Common Qualimap tools:
  bamqc          QC for SAM/BAM alignments
  rnaseq         RNA-seq alignment QC with GTF annotation
  counts         counts table QC
  multi-bamqc    compare multiple BAM QC reports
  clustering     epigenomic signal clustering
  comp-counts    compute feature counts from alignments and GTF

GUI mode:
  Start a temporary noVNC session, then open the printed URL.

    TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5801:5801" \
      taf-qualimap qualimap-gui

  Default URL:
    http://127.0.0.1:5801/vnc.html?autoconnect=1&resize=scale

  Podman is similar:
    TAFFISH_PODMAN_RUN_ARGS="-p 127.0.0.1:5801:5801" \
      taf-qualimap qualimap-gui

  Alternate port:
    TAFFISH_DOCKER_RUN_ARGS="-p 127.0.0.1:5802:5801" \
      taf-qualimap qualimap-gui --host-port 5802

  Remote server over SSH:
    ssh -L 5801:127.0.0.1:5801 user@server

  Useful GUI options:
    --geometry WxH, --port PORT, --host-port PORT, --password PASS

Command mode:
  Because this is a taf-app tool, the first non-option argument can be an
  executable inside the container. Use taf-qualimap qualimap <tool> ... for
  Qualimap subcommands, and taf-qualimap qualimap-gui for the GUI helper.

Packaged runtime:
  Qualimap official 2.3 ZIP
  OpenJDK 17
  R packages for Counts QC, GUI package checks, and related reports
  Xvfb, Openbox, x11vnc, websockify, and noVNC for GUI mode

Platform:
  Native image builds are intended for linux/amd64 and linux/arm64.
  GUI/noVNC use is best tested with Docker or Podman. Apptainer GUI behavior is
  site-dependent because it needs network, port, and X/VNC support.

Boundaries:
  - Qualimap upstream has no separate --version command; use taf-qualimap -- --help
    or taf-qualimap qualimap --help to see the QualiMap v.2.3 banner.
  - The upstream launcher is patched only to remove an obsolete Java MaxPermSize
    option so it works on modern OpenJDK.
  - Repitools is not available from Debian 12 packages, so it is installed from
    a fixed Bioconductor source tarball to satisfy Qualimap GUI and clustering
    package checks.
  - For shared machines, bind the noVNC host port to 127.0.0.1 unless you have
    explicit access control. Use --password before exposing the GUI beyond
    localhost.

Upstream:
  Homepage: http://qualimap.conesalab.org/
  Manual:   http://qualimap.conesalab.org/doc_html/index.html
  License:  GPL-2.0-only
  Cite:     Okonechnikov et al. 2016, doi:10.1093/bioinformatics/btv566
