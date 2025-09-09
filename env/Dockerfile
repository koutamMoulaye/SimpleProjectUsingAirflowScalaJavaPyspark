FROM apache/airflow:2.7.1-python3.11

USER root
RUN apt-get update && \
    apt-get install -y openjdk-17-jdk && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# JAVA_HOME portable (multi-arch)
RUN ln -s "$(readlink -f /usr/bin/javac | sed 's:/bin/javac::')" /opt/java-home
ENV JAVA_HOME=/opt/java-home

# (optionnel si le PATH n'est pas déjà correct dans l'image)

ENV PATH="/opt/spark/bin:/home/airflow/.local/bin:${PATH}"

USER airflow

# Installe SEULEMENT les extras nécessaires, AVEC constraints
ARG AIRFLOW_VERSION=2.7.1
ARG CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-3.11.txt"
RUN pip install --no-cache-dir --constraint "${CONSTRAINT_URL}" \
    apache-airflow-providers-apache-spark pyspark==3.4.1
