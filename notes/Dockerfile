FROM python:3.13-slim@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7
COPY requirements.txt /tmp/
RUN python -m venv /opt/venv \
 && /opt/venv/bin/pip install --no-cache-dir --require-hashes --only-binary=:all: -r /tmp/requirements.txt \
 && rm /tmp/requirements.txt
COPY notes_mcp.py descriptions.json /app/
WORKDIR /app
USER nobody
ENTRYPOINT ["/opt/venv/bin/python", "-I", "notes_mcp.py"]
