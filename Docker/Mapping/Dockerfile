FROM ubuntu:22.04

#Installations des packages basiques
RUN apt-get update --fix-missing && \
    apt-get install -y wget unzip tar samtools && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

#Pour des raisons de compatibilité, j'ai choisi d'extraire directement les fichiers sources
#Bowtie
RUN wget -O /tmp/bowtie https://sourceforge.net/projects/bowtie-bio/files/bowtie/0.12.7/bowtie-0.12.7-linux-x86_64.zip/download  && \
    unzip /tmp/bowtie -d /opt/  && \
    rm /tmp/bowtie

#Les points d'accès aux différents packages
ENV PATH="/opt/bowtie-0.12.7:${PATH}"
CMD ["/bin/bash"]
