FROM ubuntu:22.04

#Installations des packages basiques
RUN apt-get update --fix-missing && \
    apt-get install -y wget curl tar &&\
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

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
