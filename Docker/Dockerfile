FROM ubuntu:22.04

#Installations des packages basiques
RUN apt-get update --fix-missing && \
    apt-get install -y wget curl unzip tar python3-dev python3-pip cython3 libxml2-dev \
    libxslt1-dev zlib1g-dev build-essential libblas-dev liblapack-dev ca-certificates \
    samtools && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

#Pour des raisons de compatibilité, j'ai choisi d'extraire directement les fichiers sources
#Bowtie
RUN wget -O /tmp/bowtie https://sourceforge.net/projects/bowtie-bio/files/bowtie/0.12.7/bowtie-0.12.7-linux-x86_64.zip/download  && \
    unzip /tmp/bowtie -d /opt/  && \
    rm /tmp/bowtie && \
#Subread
    wget -O /tmp/subread https://sourceforge.net/projects/subread/files/subread-1.4.6-p3/subread-1.4.6-p3-Linux-x86_64.tar.gz/download && \
    tar -xvf /tmp/subread -C /opt/ && \
    rm /tmp/subread

#Cutadapt (remplacé : installer via pip pour éviter l'ancien 1.11 incompatible)
RUN python3 -m pip install --no-cache-dir "cutadapt>=3.5"

# Installation de SRA Toolkit
RUN set -eux; \
    SRA_URL="https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-ubuntu64.tar.gz"; \
    if ! wget -O /tmp/sratoolkit.tar.gz "$SRA_URL"; then \
        curl -fSL -o /tmp/sratoolkit.tar.gz "$SRA_URL"; \
    fi; \
    SRA_DIR="$(tar -tzf /tmp/sratoolkit.tar.gz | head -1 | cut -f1 -d'/')"; \
    tar -xzf /tmp/sratoolkit.tar.gz -C /opt/; \
    cp -r /opt/${SRA_DIR}/bin/* /usr/local/bin/; \
    chmod +x /usr/local/bin/* || true; \
    rm -f /tmp/sratoolkit.tar.gz

# Install specific versions of Snakemake and PuLP that are compatible
RUN python3 -m pip install --no-cache-dir "snakemake==7.32.4" "pulp==2.7.0"

#Les points d'accès aux différents packages
ENV PATH="/opt/bowtie-0.12.7:/opt/subread-1.4.6-p3-Linux-x86_64/bin:/opt/cutadapt-1.11/bin:${PATH}"
CMD ["/bin/bash"]
