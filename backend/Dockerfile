FROM python:3.13-slim AS base
WORKDIR /workspace/backend
ENV PYTHONPATH "${PYTHONPATH}:/workspace/backend"

# Install Spin CLI
RUN apt-get update && apt-get install -y curl git && \
    curl -fsSL https://developer.fermyon.com/downloads/install.sh | bash && \
    mv spin /usr/local/bin/ && \
    apt-get remove -y curl git && \
    apt-get autoremove -y && \
    rm -rf /var/lib/apt/lists/*

COPY wait-for-it.sh /usr/local/bin/wait-for-it.sh
RUN chmod +x /usr/local/bin/wait-for-it.sh

COPY backend/requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt


FROM base AS development
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]


FROM base AS production
RUN addgroup --system app && adduser --system --group app
USER app
COPY ./backend .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
