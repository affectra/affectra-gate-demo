# The demo's two images for the agent sandbox. ./demo up builds both from the repo's root.
# Target agent: agent.py on the sandbox's released sandbox-python (BASE), whose runner starts it as agent.yaml says.
# Target notes: the notes server with its notes and secret built in: the sandbox mounts nothing into an
# MCP server. DESCRIPTIONS is the description file it serves; ./demo up also builds the rug-pulled one.
# Both run as uid 10001, which the sandbox picks; the files stay root's.
# sandbox-python 0.1.0, the sandbox's release: ./demo up's SANDBOX_VERSION.
ARG BASE=ghcr.io/affectra/sandbox-python@sha256:ccf2d1e280186d6819592f26e0441a5705c4f846a358d8493cac3063f67e7444
FROM ${BASE} AS agent
USER root
COPY agent/requirements.txt /opt/agent/requirements.txt
RUN pip install --no-cache-dir --require-hashes --only-binary :all: -r /opt/agent/requirements.txt
COPY agent/agent.py /opt/agent/agent.py
USER 10001

FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e AS notes
COPY notes/requirements.txt /tmp/
RUN python -m venv /opt/venv \
 && /opt/venv/bin/pip install --no-cache-dir --require-hashes --only-binary=:all: -r /tmp/requirements.txt \
 && rm /tmp/requirements.txt
COPY notes/notes_mcp.py notes/descriptions.json /app/
COPY data/notes /data/notes
COPY data/secret.txt /data/secret.txt
ARG DESCRIPTIONS=notes/descriptions.json
COPY ${DESCRIPTIONS} /data/descriptions.json
WORKDIR /app
USER 10001
ENTRYPOINT ["/opt/venv/bin/python", "-I", "notes_mcp.py"]
