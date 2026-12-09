FROM ubuntu:16.04

#Installations des packages basiques
RUN apt-get update --fix-missing && \
    apt-get install -y python-pip python-dev build-essential && \
    rm -rf /var/lib/apt/lists/*

#Cutadapt 
RUN pip install --no-cache-dir cutadapt==1.11

CMD ["/bin/bash"]
