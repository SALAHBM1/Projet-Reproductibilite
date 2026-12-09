FROM ubuntu:22.04

#Installations des packages basiques
RUN apt-get update --fix-missing && \
    apt-get install -y wget tar && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

#Subread
RUN wget -O /tmp/subread https://sourceforge.net/projects/subread/files/subread-1.4.6-p3/subread-1.4.6-p3-Linux-x86_64.tar.gz/download && \
    tar -xvf /tmp/subread -C /opt/ && \
    rm /tmp/subread

#Les points d'accès aux différents packages
ENV PATH="/opt/subread-1.4.6-p3-Linux-x86_64/bin:${PATH}"
CMD ["/bin/bash"]
