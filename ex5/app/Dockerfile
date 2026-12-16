FROM python:3.12-slim
WORKDIR /app
# dépendances d'abord (cache)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# puis le code
COPY . .
EXPOSE 5000
RUN useradd -m appuser
USER appuser
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]