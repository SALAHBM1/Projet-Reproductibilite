FROM continuumio/miniconda3

# Depots utiles
RUN conda config --add channels defaults \
 && conda config --add channels bioconda \
 && conda config --add channels conda-forge

# Creation de l'environnement
RUN conda create -y -n deseq2_env \
    r-base=3.4.1 \
    bioconductor-deseq2=1.16.1 \
    r-factominer=1.41 \
    r-factoextra=1.0.5 \
    conda-forge::libgfortran=3 \
    conda-forge::r-rmarkdown \
    bioconda::bioconductor-keggrest \
    && conda clean -afy

# Utiliser l'environnement par défaut
SHELL ["bash", "-lc"]
RUN echo "conda activate deseq2_env" >> ~/.bashrc

CMD ["bash"]

ENV PATH=/opt/conda/envs/deseq2_env/bin:$PATH

# Voir les versions
# RUN R -e "R.version"
# RUN R -e "library(DESeq2); packageVersion('DESeq2')"
