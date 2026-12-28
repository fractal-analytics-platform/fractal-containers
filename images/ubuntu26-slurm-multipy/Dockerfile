FROM ghcr.io/fractal-analytics-platform/ubuntu26-slurm:0.1

ARG DEBIAN_FRONTEND=noninteractive

RUN add-apt-repository ppa:deadsnakes/ppa

RUN which python3
RUN python3 --version

# Install non-standard Python versions
RUN apt install -y python3.11 python3.11-venv
RUN apt install -y python3.12 python3.12-venv
RUN apt install -y python3.13 python3.13-venv
RUN apt install -y python3.15 python3.15-venv

# Create a venv for each Python version
RUN python3.11 -m venv /.venv3.11
RUN python3.12 -m venv /.venv3.12
RUN python3.13 -m venv /.venv3.13
RUN python3.14 -m venv /.venv3.14
RUN python3.15 -m venv /.venv3.15
