FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/panel

WORKDIR /panel

RUN pip install --no-cache-dir fastapi "uvicorn[standard]"

COPY app/ /panel/app/

EXPOSE 8860

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8860"]
