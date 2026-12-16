FROM python:3.12-slim
WORKDIR /app
# on copie d'abord requirements.txt pour profiter du cache
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# ensuite le code
COPY app.py .
EXPOSE 5000
CMD ["flask", "--app", "app", "run", "--host=0.0.0.0", "--port=5000"]
