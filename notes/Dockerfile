FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e
COPY requirements.txt /tmp/
RUN python -m venv /opt/venv \
 && /opt/venv/bin/pip install --no-cache-dir --require-hashes --only-binary=:all: -r /tmp/requirements.txt \
 && rm /tmp/requirements.txt
COPY notes_mcp.py descriptions.json /app/
WORKDIR /app
USER nobody
ENTRYPOINT ["/opt/venv/bin/python", "-I", "notes_mcp.py"]
