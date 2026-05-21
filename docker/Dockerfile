ARG QUALIMAP_VERSION=2.3

FROM debian:12-slim AS novnc

ENV DEBIAN_FRONTEND=noninteractive

ARG NOVNC_VERSION=1.7.0
ARG NOVNC_SOURCE_SHA256=b1003a11b6e6e8d8f7f5e5586daae7f8ca651d8aee0aa155ff9ac841c48f52c6

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        ca-certificates \
        curl; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
        -o /tmp/novnc.tar.gz \
        "https://github.com/novnc/noVNC/archive/refs/tags/v${NOVNC_VERSION}.tar.gz"; \
    echo "${NOVNC_SOURCE_SHA256}  /tmp/novnc.tar.gz" | sha256sum -c -; \
    mkdir -p /opt; \
    tar -xzf /tmp/novnc.tar.gz -C /opt; \
    mv "/opt/noVNC-${NOVNC_VERSION}" /opt/noVNC; \
    rm -f /tmp/novnc.tar.gz

FROM debian:12-slim AS fetcher

ARG QUALIMAP_VERSION
ARG QUALIMAP_ZIP_SHA256=2a04dd864b712da30923cce3bc8dfc6ea59612118e8b0ff1a246fe43b8d34c40

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        ca-certificates \
        curl \
        unzip; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
        -o qualimap.zip \
        "https://bitbucket.org/kokonech/qualimap/downloads/qualimap_v${QUALIMAP_VERSION}.zip"; \
    echo "${QUALIMAP_ZIP_SHA256}  qualimap.zip" | sha256sum -c -; \
    unzip -q qualimap.zip -d /opt; \
    mv "/opt/qualimap_v${QUALIMAP_VERSION}" /opt/qualimap; \
    chmod +x /opt/qualimap/qualimap; \
    sed -i 's/ -XX:MaxPermSize=1024m//' /opt/qualimap/qualimap; \
    test -s /opt/qualimap/qualimap.jar; \
    test -s /opt/qualimap/LICENSE; \
    rm -rf /tmp/build

FROM debian:12-slim

ARG QUALIMAP_VERSION
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security
ARG GSMOOTHR_VERSION=0.1.7
ARG GSMOOTHR_SOURCE_SHA256=5af8dd53b3ef7266a352df4b3a18de368cd66e704785037e31a00c39d004c571
ARG REPITOOLS_VERSION=1.50.0
ARG REPITOOLS_SOURCE_SHA256=2fbd368ccfaeac7b5e8665ec3f780c6d1eafff0b2bb1f1bd42b2dc79228ff1fa

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=5 update \
       && apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
            ca-certificates \
            build-essential \
            curl \
            dbus-x11 \
            fontconfig \
            fonts-dejavu-core \
            ghostscript \
            libasound2 \
            libx11-6 \
            libxext6 \
            libxi6 \
            libxrandr2 \
            libxrender1 \
            libxtst6 \
            openbox \
            openjdk-17-jre \
            procps \
            python3-websockify \
            r-base-core \
            r-bioc-bsgenome \
            r-bioc-dnacopy \
            r-bioc-edger \
            r-bioc-genomicfeatures \
            r-bioc-genomicalignments \
            r-bioc-noiseq \
            r-bioc-rsamtools \
            r-bioc-rtracklayer \
            r-cran-cluster \
            r-cran-gplots \
            r-cran-mass \
            r-cran-optparse \
            r-cran-rsolnp \
            r-cran-xml \
            unzip \
            websockify \
            x11vnc \
            xauth \
            xvfb; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
        -o /tmp/gsmoothr.tar.gz \
        "https://download.r-forge.r-project.org/src/contrib/gsmoothr_${GSMOOTHR_VERSION}.tar.gz"; \
    echo "${GSMOOTHR_SOURCE_SHA256}  /tmp/gsmoothr.tar.gz" | sha256sum -c -; \
    R CMD INSTALL /tmp/gsmoothr.tar.gz; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
        -o /tmp/Repitools.tar.gz \
        "https://bioconductor.uib.no/packages/3.19/bioc/src/contrib/Repitools_${REPITOOLS_VERSION}.tar.gz"; \
    echo "${REPITOOLS_SOURCE_SHA256}  /tmp/Repitools.tar.gz" | sha256sum -c -; \
    R CMD INSTALL /tmp/Repitools.tar.gz; \
    Rscript -e "library(gsmoothr); library(Repitools)"; \
    apt-get purge -y --auto-remove build-essential; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/* /tmp/gsmoothr.tar.gz /tmp/Repitools.tar.gz

COPY --from=fetcher /opt/qualimap/ /opt/qualimap/
COPY --from=novnc /opt/noVNC/ /opt/noVNC/
COPY docker/qualimap-gui /usr/local/bin/qualimap-gui

RUN set -eux; \
    ln -s /opt/qualimap/qualimap /usr/local/bin/qualimap; \
    chmod +x /usr/local/bin/qualimap-gui; \
    command -v qualimap; \
    command -v qualimap-gui; \
    command -v java; \
    command -v Rscript; \
    command -v Xvfb; \
    command -v x11vnc; \
    command -v websockify; \
    command -v openbox; \
    java -version 2>&1 | grep -E "version|openjdk" >/dev/null; \
    Rscript -e "library(optparse); library(NOISeq); library(XML); library(Rsamtools); library(GenomicFeatures); library(rtracklayer); library(MASS); library(gsmoothr); library(Repitools)"; \
    qualimap --help 2>&1 | grep -F "QualiMap v.${QUALIMAP_VERSION}" >/dev/null; \
    { qualimap bamqc --help 2>&1 || true; } | grep -F "usage: qualimap bamqc" >/dev/null; \
    { qualimap counts --help 2>&1 || true; } | grep -F "usage: qualimap counts" >/dev/null; \
    { qualimap clustering --help 2>&1 || true; } | grep -F "usage: qualimap clustering" >/dev/null; \
    qualimap-gui --help | grep -F "browser-accessible noVNC session" >/dev/null

RUN set -eux; \
    mkdir -p /tmp/qualimap-check; \
    cd /tmp/qualimap-check; \
    printf '@HD\tVN:1.6\tSO:coordinate\n@SQ\tSN:chr1\tLN:100\nr001\t0\tchr1\t1\t60\t10M\t*\t0\t0\tACGTACGTAA\tFFFFFFFFFF\n' > tiny.sam; \
    qualimap bamqc -bam tiny.sam -outdir bamqc --java-mem-size=512M >/tmp/qualimap-bamqc.log 2>&1; \
    test -s bamqc/qualimapReport.html; \
    test -s bamqc/genome_results.txt; \
    grep -F "number of reads = 1" bamqc/genome_results.txt >/dev/null; \
    cp -a bamqc bamqc2; \
    printf 'sample1\tbamqc\nsample2\tbamqc2\n' > multi-bamqc.tsv; \
    qualimap multi-bamqc -d multi-bamqc.tsv -outdir multi-bamqc --java-mem-size=512M >/tmp/qualimap-multi-bamqc.log 2>&1; \
    find multi-bamqc -type f -name '*.html' -print -quit | grep -q .; \
    printf 'gene1\t10\ngene2\t20\ngene3\t5\ngene4\t1\n' > counts1.tsv; \
    printf 'gene1\t12\ngene2\t25\ngene3\t4\ngene4\t2\n' > counts2.tsv; \
    printf 'sample1\tcontrol\tcounts1.tsv\t2\nsample2\ttreated\tcounts2.tsv\t2\n' > counts.design.tsv; \
    qualimap counts -d counts.design.tsv -outdir counts --java-mem-size=512M >/tmp/qualimap-counts.log 2>&1; \
    find counts -type f -name '*.html' -print -quit | grep -q .; \
    rm -rf /tmp/qualimap-check

WORKDIR /root

ENV QUALIMAP_HOME=/opt/qualimap
ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=qualimap
