# This image has selenium and chrome driver already installed
FROM rofrano/pipeline-selenium:latest

# Set up the Python development environment
WORKDIR /app
COPY pyproject.toml poetry.lock ./
RUN python3 -m pip install --upgrade pip poetry && \
    poetry config virtualenvs.create false && \
    poetry install --no-root
# Install user mode tools
COPY .devcontainer/scripts/install-tools.sh /tmp/
RUN cd /tmp && bash ./install-tools.sh
