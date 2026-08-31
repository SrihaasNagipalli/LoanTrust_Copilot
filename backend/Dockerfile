FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Ensure entrypoint has LF line endings (fix CRLF uploaded from Windows)
RUN sed -i 's/\r$//' entrypoint.sh || true

RUN chmod +x entrypoint.sh
# Create /src symlink so tests referencing /src paths work in container
RUN ln -s /app /src || true
EXPOSE 8000
CMD ["./entrypoint.sh"]
